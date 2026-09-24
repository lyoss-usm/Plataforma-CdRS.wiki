# Índice

- [1. Flujos de Negocio (Préstamos)](#1-flujos-de-negocio-préstamos)
  - [1.1 Solicitudes Web](#11-solicitudes-web)
  - [1.2 Préstamos General](#12-préstamos-general)
  - [1.3 Préstamo en Juntas Masivas (Cajero)](#13-préstamo-en-juntas-masivas-cajero)
  - [1.4 Devolución y Revisión](#14-devolución-y-revisión)
- [2. Flujos de Inventario](#2-flujos-de-inventario)
  - [2.1 Creación/Edición de un Juego y Ejemplar](#21-creaciónedición-de-un-juego-y-ejemplar)
  - [2.2 Auto-completado desde BGG](#22-auto-completado-desde-bgg)
  - [2.3 Juegos Externos](#23-juegos-externos)
  - [2.4 Lectura y Despliegue de Catálogo](#24-lectura-y-despliegue-de-catálogo)
- [3. Flujos de Administración (Usuarios y Moderación)](#3-flujos-de-administración-usuarios-y-moderación)
  - [3.1 Gestión de Usuarios del Staff](#31-gestión-de-usuarios-del-staff)
  - [3.2 Invitación y Alta de nuevo Staff](#32-invitación-y-alta-de-nuevo-staff)
  - [3.3 Permisos por rol](#33-permisos-por-rol)
  - [3.4 Baneo de Usuarios (temporal y permanente)](#34-baneo-de-usuarios-temporal-y-permanente)
- [4. Flujos de Datos (Exportables)](#4-flujos-de-datos-exportables)
  - [4.1 Exportación de Datos a CSV](#41-exportación-de-datos-a-csv)
  - [4.2 Métricas Rápidas (dashboard)](#42-métricas-rápidas-dashboard)

---

# 1. Flujos de Negocio (Préstamos)

Flujos que cubren el ciclo de vida operativo de los préstamos: desde que el sansano solicita por la
web o se presenta en el mesón, hasta que el ejemplar vuelve a estar disponible. Todos los préstamos
pasan por una `Solicitud` (único puente hacia el `Ejemplar`); la diferencia entre flujos está en el
**canal de origen** (web vs presencial) y en el **contexto operativo** (general vs junta). Formalizan
el flujo humano descrito en [Introducción](https://github.com/lyoss-usm/Plataforma-CdRS/wiki/Introduccion),
ahora con los estados y transiciones del [Modelo de Datos](https://github.com/lyoss-usm/Plataforma-CdRS/wiki/Modelo-Base-de-Datos).

## 1.1 Solicitudes Web

Es el **canal de entrada** del préstamo por la web: el sansano, sin iniciar sesión, recorre el
catálogo ([#3](https://github.com/lyoss-usm/Plataforma-CdRS/issues/3)), elige un **Juego** del
catálogo (los juegos base y las expansiones se listan y se solicitan igual) y completa el formulario
([#4](https://github.com/lyoss-usm/Plataforma-CdRS/issues/4)). El sistema **asigna por defecto** el
ejemplar disponible al crear la `Solicitud`; el sansano **no elige la copia concreta**. Su único
efecto es crear una `Solicitud` en estado **Pendiente**; atenderla (convertirla en préstamo) ya
pertenece al flujo de Préstamos General ([1.2](#12-préstamos-general)).

### Participantes

- **Sansano (público)**: navega el catálogo, elige un Juego (juego base o expansión, se listan igual)
  y envía el formulario; no elige la copia concreta.
- **Sistema**: Supabase (base de datos).

### Precondiciones

- El Juego solicitado tiene al menos un `Ejemplar` con `estadoEjemplar = 'En bodega'`; idealmente
  también `estadoCompletitud = 'Completo'` (si solo quedan copias `'Incompleto'` disponibles, el
  flujo deriva al caso de coordinación por correo).
- El sansano elige un **Juego** del catálogo (juego base o expansión); la copia (`idEjemplar`) la
  asigna el **servidor** al crear la solicitud (asignación por defecto, ver Notas).
- El RUT del sansano **no** tiene una `Suspension` activa; si la tiene, **la capa de datos** rechaza
  el `INSERT` de la `Solicitud` (policy RLS o trigger), no el formulario. Ver
  [3.4](#34-baneo-de-usuarios-temporal-y-permanente) y
  [#7](https://github.com/lyoss-usm/Plataforma-CdRS/issues/7).
- El formulario valida formato de RUT/ROL con dígito verificador, correo institucional, teléfono y
  el checkbox de Términos y Condiciones ([#4](https://github.com/lyoss-usm/Plataforma-CdRS/issues/4)).
- **Paginación obligatoria** y filtros **server-side con debounce** (nunca traer todos los
  registros, ni golpear la DB en cada carácter).

### Flujo

```mermaid
sequenceDiagram
    autonumber
    actor U as Sansano (web)
    participant W as Web pública (catálogo #3 / formulario #4)
    participant DB as Supabase

    U->>W: (1) Carga la 1ª página de Juegos (todos, con su indicador de disponibilidad)
    W->>DB: (2) SELECT "Juego" paginado + disponibilidad derivada (EXISTS de Ejemplar 'En bodega')
    DB-->>W: (3) Página N de Juegos + "hay más"
    opt Scroll / "Cargar más"
        W->>DB: (4) SELECT de la siguiente página
        DB-->>W: (5) Siguientes Juegos
    end
    opt Filtros (nombre, jugadores, categoría, ...)
        U->>W: (6) Escribe/selecciona filtros
        W->>DB: (7) SELECT filtrado + paginado (debounce ~300ms, nombreJuego ILIKE + unaccent)
        DB-->>W: (8) Página filtrada
    end
    U->>W: (9) Selecciona un Juego del catálogo (juego base o expansión, con su indicador de disponibilidad)
    U->>W: (10) Completa formulario: contacto, fechaSeleccionada, términos
    W->>W: (11) Valida formato (RUT/ROL con dígito verificador, correo, teléfono)
    W->>DB: (12) El INSERT de la Solicitud se evalúa contra una Suspension activa (policy RLS/trigger, idx_suspencion_sansano_fecha_fin) → rechazo si existe
    W->>DB: (13) Crea/actualiza el Sansano si no existe (createSansanoSchema)
    W->>DB: (14) Asigna la copia por defecto (RPC/trigger: Ejemplar 'En bodega' y 'Completo', FOR UPDATE SKIP LOCKED)
    alt Hay copia 'Completo' disponible
        W->>DB: (15) INSERT Solicitud → 'Pendiente' (idEjemplar asignado, fechaSeleccionada, fechaSolicitud = now())
        DB-->>W: (16) Solicitud creada
        W-->>U: (17) Confirmación + botón deshabilitado (anti-duplicado)
    else Solo quedan copias 'En bodega' pero 'Incompleto'
        W->>DB: (18) INSERT Solicitud → 'Pendiente' (copia disponible asignada, marcada para coordinación)
        DB-->>W: (19) Solicitud creada (pendiente de coordinación)
        W-->>U: (20) "Recibimos tu solicitud, el Club de Rol te contactará para coordinar el préstamo"
    end
```

### Transiciones de estado involucradas

| Entidad | Transición |
|---|---|
| `Solicitud.estadoSolicitud` | → Pendiente (aquí solo nace; Aprobada/Rechazada/Vencida se ven en [1.2](#12-préstamos-general)) |
| `Ejemplar.estadoEjemplar` | Sin cambios (sigue 'En bodega' hasta que el préstamo se realiza) |

### Notas

- **Catálogo paginado**: se listan TODOS los Juegos con su indicador de disponibilidad
  (`EXISTS` de un Ejemplar 'En bodega', apoyado en el índice `idx_ejemplar_juego_estado`). Nunca se
  sirve una operación que devuelva todos los registros de golpe (`max_rows = 1000` de la API actúa
  de tope duro).
- **Filtros server-side con debounce**: nombre (`ILIKE` + `unaccent`, insensible a mayúsculas y
  acentos) y propiedades combinables; el debounce evita una petición por cada carácter.
- **Asignación por defecto (server-side)**: el sansano **no elige la copia** en el formulario; al
  crear la `Solicitud`, el servidor asigna automáticamente un `Ejemplar` `'En bodega'` del Juego
  elegido (idealmente `'Completo'`). La selección es **atómica** (una función/RPC con `FOR UPDATE
  SKIP LOCKED`) para que dos solicitudes simultáneas no reciban la misma copia. La `Solicitud` guarda
  ese `idEjemplar` asignado, no un "cualquier copia".
- **Concurrencia**: la asignación atómica evita que dos `Solicitud` Pendientes nazcan con la misma
  copia. Aun así, la copia asignada puede dejar de estar disponible al momento de atender (se prestó
  por otro canal o pasó a revisión); en ese caso el Staff la **reasigna** en
  [1.2](#12-préstamos-general) (fallback, no la mecánica normal).
- **Copias defectuosas (coordinación por correo)**: si el Juego solo tiene copias `'En bodega'` pero
  `'Incompleto'`, la `Solicitud` nace **Pendiente** igual y la UI comunica que el Club de Rol
  contactará al solicitante. El **Staff** es responsable de **enviar el correo** con los datos de la
  solicitud para acordar el préstamo (coordinación manual; el envío automatizado queda fuera del MVP
  y es "futuro" según el RFC).
- No requiere autenticación: escribe con la anon key y políticas RLS de solo escritura acotadas a la
  creación de `Solicitud` ([#7](https://github.com/lyoss-usm/Plataforma-CdRS/issues/7)).
- **Baneo en la capa de datos**: el rechazo por `Suspension` activa se aplica en el `INSERT` de la
  `Solicitud` (policy RLS o trigger), no como validación del cliente; la UI únicamente comunica el
  rechazo ([#7](https://github.com/lyoss-usm/Plataforma-CdRS/issues/7),
  [#21](https://github.com/lyoss-usm/Plataforma-CdRS/issues/21)).
- **Validación en la DB (a revisar)**: el trigger `fn_validar_solicitud` aún exige que el
  `idEjemplar` corresponda a un `'Juego base'` y que, si se acompaña de `idExpansion`, esta sea del
  mismo juego base. Con el catálogo unificado (una expansión se solicita como cualquier Juego), esa
  restricción queda **pendiente de ajuste** para permitir solicitar una expansión directamente.
  Complementa al `CHECK chk_juego_base_expansion` sobre `Juego` (ver
  [2.1](#21-creaciónedición-de-un-juego-y-ejemplar)).
- El botón de envío queda **deshabilitado** tras el envío exitoso ([#4](https://github.com/lyoss-usm/Plataforma-CdRS/issues/4)).

### Referencias

Issues [#3](https://github.com/lyoss-usm/Plataforma-CdRS/issues/3) (Catálogo),
[#4](https://github.com/lyoss-usm/Plataforma-CdRS/issues/4) (Formulario de solicitud),
[#7](https://github.com/lyoss-usm/Plataforma-CdRS/issues/7) (Auth/RLS),
[#18](https://github.com/lyoss-usm/Plataforma-CdRS/issues/18) (Reasignación de la copia al atender),
[#21](https://github.com/lyoss-usm/Plataforma-CdRS/issues/21) (Suspensiones) y maquetas de
[#23](https://github.com/lyoss-usm/Plataforma-CdRS/issues/23).

## 1.2 Préstamos General

Es el flujo **canal presencial/base** que convierte en préstamo real lo que nace como `Solicitud`
Pendiente en [1.1](#11-solicitudes-web) (o lo descarta). Lo ejecuta el **Staff Senior/Directivo** desde
`/admin/solicitudes`; al atender, el sistema cambia automáticamente el estado del juego a **Prestado**
([#18](https://github.com/lyoss-usm/Plataforma-CdRS/issues/18)). Aquí el Staff puede **reasignar la
copia** (fallback) si la asignada por defecto en [1.1](#11-solicitudes-web) ya no está disponible al
momento de atender.

### Participantes

- **Staff (Senior/Directivo)**: atendió la solicitud, confirma/cambia el ejemplar y crea el préstamo.
- **Sansano (indirecto)**: su solicitud quedó Pendiente; debe presentarse el día agendado.
- **Sistema**: Supabase — transición atómica de `Solicitud` + `Ejemplar` + `Prestamo`.

### Precondiciones

- Staff autenticado con rol **Senior o Directivo** (ver [3.3](#33-permisos-por-rol)); el guard de
  `/admin/*` y las políticas RLS restringen el acceso ([#7](https://github.com/lyoss-usm/Plataforma-CdRS/issues/7)).
- Existe una `Solicitud` en estado **Pendiente** y su `fechaSeleccionada` es la fecha de retiro
  agendada; si ya pasó, quedó **Vencida** y no se atiende.
- El ejemplar asignado en [1.1](#11-solicitudes-web) (o el que elija el Staff al reasignar) está
  **`'En bodega'`**.
- El RUT del sansano **no** tiene una `Suspension` vigente al momento de atender ([3.4](#34-baneo-de-usuarios-temporal-y-permanente)).

### Flujo

```mermaid
sequenceDiagram
    autonumber
    actor S as Staff (Senior/Directivo)
    participant W as Panel admin (Solicitudes Web #18)
    participant DB as Supabase

    S->>W: (1) Entra a /admin/solicitudes (guard: sesión + rol)
    W->>DB: (2) SELECT "Solicitud" paginado + filtro por estado (idx_solicitud_estado_fecha_seleccionada)
    DB-->>W: (3) Página N de solicitudes + "hay más"
    opt Filtro por estado (Pendiente/Aprobada/Rechazada/Vencida)
        S->>W: (4) Selecciona estado
        W->>DB: (5) SELECT filtrado + paginado
        DB-->>W: (6) Página filtrada
    end
    S->>W: (7) Abre el detalle de una Solicitud Pendiente
    W->>DB: (8) SELECT datos del sansano + el Juego y su copia asignada
    DB-->>W: (9) Detalle + demás copias 'En bodega' del mismo Juego
    opt Copia asignada ya no disponible (fallback)
        S->>W: (10) Reasigna el idEjemplar por otra copia 'En bodega'
    end
    S->>W: (11) Decide **atender** o **descartar**
    alt Atender
        W->>DB: (12) Transacción: Solicitud → 'Aprobada', Ejemplar → 'Prestado', INSERT Prestamo 'Activo' (fechaRetiro, rutPrestador)
        DB-->>W: (13) Préstamo creado
        W-->>S: (14) Confirmación, la solicitud sale de Pendiente
    else Descartar
        W->>DB: (15) UPDATE Solicitud → 'Rechazada'
        DB-->>W: (16) Resultado
    end
    opt Vencimiento automático
        DB->>DB: (17) Pasa a 'Vencida' las Pendientes con fechaSeleccionada < hoy (idx_solicitud_estado_fecha_seleccionada)
    end
```

### Transiciones de estado involucradas

| Entidad | Transición |
|---|---|
| `Solicitud.estadoSolicitud` | Pendiente → **Aprobada** (atendida) / **Rechazada** (descartada) / **Vencida** (automática, no se retiró el día agendado) |
| `Ejemplar.estadoEjemplar` | `'En bodega'` → **`'Prestado'`** (la copia solicitada) |
| `Prestamo.estadoPrestamo` | Nace en **`'Activo'`** con `fechaRetiro` y `rutPrestador`; Devuelto/Cerrado se ven en [1.4](#14-devolución-y-revisión) |

### Notas

- **Solo Senior/Directivo** atienden solicitudes web; el Junior queda limitado a junta
  ([3.3](#33-permisos-por-rol), [#18](https://github.com/lyoss-usm/Plataforma-CdRS/issues/18)).
- **Reasignación de ejemplar (fallback)**: la copia se asigna al crear la `Solicitud` en
  [1.1](#11-solicitudes-web). Si al atender esa copia ya no está `'En bodega'` (se prestó por otro
  canal o pasó a revisión), el Staff la reemplaza por otra copia `'En bodega'` del mismo Juego. No es
  la mecánica normal del flujo.
- **`tipoDocumento` = NULL**: en préstamos generales no se retiene documento físico (el solicitante
  se identifica por RUT/ROL); el documento (Carnet/TNE/TUI/Otro) aplica solo al flujo de junta
  ([1.3](#13-préstamo-en-juntas-masivas-cajero)).
- **Transición atómica**: `Solicitud→Aprobada` + `Ejemplar→Prestado` + `INSERT Prestamo` se ejecutan
  en una sola transacción para no dejar estados a medias.
- **Paginación y filtros** por estado de la solicitud (criterios de [#18](https://github.com/lyoss-usm/Plataforma-CdRS/issues/18)); se apoya en
  `idx_solicitud_estado_fecha_seleccionada`.
- El **cambio de estado del juego a Prestado es automático** al atender (criterio de
  [#18](https://github.com/lyoss-usm/Plataforma-CdRS/issues/18)), no una edición manual del staff.

### Referencias

Issues [#18](https://github.com/lyoss-usm/Plataforma-CdRS/issues/18) (Gestión de solicitudes web),
[#7](https://github.com/lyoss-usm/Plataforma-CdRS/issues/7) (Auth/RLS), [#3](https://github.com/lyoss-usm/Plataforma-CdRS/issues/3)/
[#4](https://github.com/lyoss-usm/Plataforma-CdRS/issues/4) (origen del flujo) y maqueta de
[#24](https://github.com/lyoss-usm/Plataforma-CdRS/issues/24).

## 1.3 Préstamo en Juntas Masivas (Cajero)

Es el flujo del **mesón en Juntas Masivas / Nerdonomicon**: una interfaz tipo "punto de venta"
**mobile-first** para registrar préstamos y devoluciones en segundos
([#17](https://github.com/lyoss-usm/Plataforma-CdRS/issues/17)). A diferencia de
[1.1](#11-solicitudes-web), no hay solicitud previa del sansano: el **Staff (Junior)** escanea/ingresa
el `idEjemplar`, identifica al solicitante por su documento y el sistema crea la `Solicitud` y el
`Prestamo` en una sola transacción. Todo préstamo igual pasa por una `Solicitud` (único puente hacia
el `Ejemplar`): aquí nace ya **Aprobada** porque el ejemplar se retira de inmediato.

### Participantes

- **Staff (Junior, y Senior/Directivo en junta)**: cajero que atiende en el mesón, escanea el código
  y registra al solicitante.
- **Sansano (presencial)**: se presenta con su documento de identificación y pide un juego.
- **Sistema**: Supabase — validaciones en la capa de datos y transacción
  `Solicitud` + `Ejemplar` + `Prestamo`.

### Precondiciones

- Staff autenticado con rol que permita préstamos de **junta** (Junior, Senior o Directivo); el guard
  de `/admin/*` y las políticas RLS restringen el acceso ([#7](https://github.com/lyoss-usm/Plataforma-CdRS/issues/7),
  [3.3](#33-permisos-por-rol)).
- El ejemplar buscado/escaneado existe y está **`'En bodega'`** (y completo).
- El solicitante **no** tiene una `Suspension` vigente; la capa de datos rechaza el registro
  ([#21](https://github.com/lyoss-usm/Plataforma-CdRS/issues/21), [3.4](#34-baneo-de-usuarios-temporal-y-permanente)).
- Identificación del solicitante por **documento** (Carnet/TNE/TUI/Otro) o RUT.
- Terminal móvil del mesón con respuesta **< 2 segundos** (RFC).

### Flujo

```mermaid
sequenceDiagram
    autonumber
    actor S as Staff (Cajero)
    participant W as Panel cajero (Préstamos Juntas #17)
    participant DB as Supabase

    S->>W: (1) Entra al modo Juntas (guard: sesión + rol)
    opt Buscar/identificar el ejemplar
        S->>W: (2) Escanea el QR o escribe el idEjemplar
        W->>DB: (3) SELECT Ejemplar + Juego por idEjemplar (idx_ejemplar_juego_estado)
        DB-->>W: (4) Ficha del juego (disponibilidad 'En bodega', detalle y completitud)
        opt Código inexistente o ejemplar no disponible
            W-->>S: (5) Aviso visual (no disponible, perdido, pendiente de revisión, etc.)
        end
    end
    S->>W: (6) Identifica al solicitante (RUT o búsqueda por documento)
    W->>DB: (7) SELECT Sansano por rutSansano, crea si no existe (createSansanoSchema, idCargo NULL)
    W->>DB: (8) Verifica Suspension activa del RUT (idx_suspencion_sansano_fecha_fin) → rechazo si existe
    DB-->>W: (9) Solicitud válida, no suspendido
    S->>W: (10) Retiene documento y crea el préstamo
    W->>DB: (11) Transacción: INSERT Solicitud → 'Aprobada' (fechaSeleccionada = hoy), Ejemplar → 'Prestado', INSERT Prestamo 'Activo' (tipoDocumento, rutPrestador)
    DB-->>W: (12) Préstamo activo creado
    W-->>S: (13) Préstamo iniciado (visible en la ficha del juego)
    opt Cambiar de juego al instante
        S->>W: (14) Debe terminar el préstamo actual antes de prestar otro juego
        W->>DB: (15) UPDATE Prestamo → 'Devuelto' + fechaDevolucion (rutReceptor), Ejemplar → 'Para revisar'
        DB-->>W: (16) Préstamo devuelto, ejemplar 'Para revisar' (quedará 'En bodega' tras la revisión, ver 1.4)
        S->>W: (17) Repite desde el paso (2) con el nuevo juego
    end
```

> [!NOTE]
> **Cambio rápido de juego**: al terminar el préstamo en el mesón (paso 15) el ejemplar **no** vuelve
> de inmediato a `'En bodega'`: pasa a **`'Para revisar'`** y recién tras la revisión de completitud
> del Club de Rol queda disponible (ver [1.4](#14-devolución-y-revisión)).

### Transiciones de estado involucradas

| Entidad | Transición |
|---|---|
| `Solicitud.estadoSolicitud` | Nace **`'Aprobada'`** en el registro presencial (el ejemplar ya se retiró) |
| `Ejemplar.estadoEjemplar` | `'En bodega'` → **`'Prestado'`**; al terminar pasa a **`'Para revisar'`** y la revisión lo deja `'En bodega'` ([1.4](#14-devolución-y-revisión)) |
| `Prestamo.estadoPrestamo` | Nace en **`'Activo'`** con `tipoDocumento` y `rutPrestador`; pasa a `'Devuelto'` al terminar |

### Notas

- **Elección de la copia (presencial)**: el mesón escanea/elige la copia **física** (`idEjemplar` del
  QR); no hay selector de copias. Si solo queda una copia `'Incompleto'`, el Staff lo comunica en el
  momento y decide (no aplica el correo de coordinación de [1.1](#11-solicitudes-web)).
- **Identificación por documento**: a diferencia del préstamo general ([1.2](#12-préstamos-general)),
  donde `tipoDocumento` es `NULL`, en junta el mesón retiene un documento físico
  (Carnet/TNE/TUI/Otro) que queda guardado en el `Prestamo`.
- **`idEjemplar` gestionado como QR**: se ingresa escaneando el código o a mano; la búsqueda se apoya
  en `idx_ejemplar_juego_estado`.
- **Junior habilitado**: es su flujo principal (rol con solo préstamos de junta); Senior y Directivo
  también lo operan. Ver [3.3](#33-permisos-por-rol).
- **Alta inmediata del solicitante**: si el sansano no existe, el cajero lo crea en el momento
  (`createSansanoSchema`, sin `idCargo`) para no frenar la fila del mesón.
- **Baneo también presencial**: la `Suspension` vigente bloquea el registro en el mesón
  ([#21](https://github.com/lyoss-usm/Plataforma-CdRS/issues/21)), igual que en la web.
- **Cambio de juego al instante** ([#17](https://github.com/lyoss-usm/Plataforma-CdRS/issues/17)):
  terminar el préstamo actual y empezar otro; el ejemplar queda `'Para revisar'` y tras la revisión
  vuelve a `'En bodega'` (ver nota ***NOTE*** de arriba y [1.4](#14-devolución-y-revisión)).
- **Rendimiento**: la operación entera debe ejecutarse en menos de 2 segundos (RFC), priorizando la
  experiencia mobile del mesón.

### Referencias

Issues [#17](https://github.com/lyoss-usm/Plataforma-CdRS/issues/17) (Gestión de préstamos presenciales),
[#7](https://github.com/lyoss-usm/Plataforma-CdRS/issues/7) (Auth/RLS),
[#21](https://github.com/lyoss-usm/Plataforma-CdRS/issues/21) (Suspensiones),
[#16](https://github.com/lyoss-usm/Plataforma-CdRS/issues/16) (épica administrativa) y maqueta de
[#24](https://github.com/lyoss-usm/Plataforma-CdRS/issues/24). El registro directo de usuarios en el
panel proviene del RFC (Requisitos Funcionales, sección Administrativo).

## 1.4 Devolución y Revisión

Cierra el ciclo del préstamo: el sansano devuelve el juego, el Staff registra la **devolución** y la
**revisión de completitud** decide cuándo el ejemplar vuelve a estar disponible. Aplica tanto a
préstamos generales ([1.2](#12-préstamos-general)) como de junta
([1.3](#13-préstamo-en-juntas-masivas-cajero)). El modelo separa dos momentos en `Prestamo`:
**`'Devuelto'`** (los ítems regresaron y quedan **pendientes de revisión**) y **`'Cerrado'`** (ítems
revisados y proceso finalizado). Al devolverse, el ejemplar pasa de **`'Prestado'`** a
**`'Para revisar'`** solo para **actualizar su completitud**; al finalizar la revisión **siempre**
vuelve a `'En bodega'` (el retiro del inventario, si corresponde, es otro flujo de 2. Inventario).

### Participantes

- **Sansano**: devuelve el juego al club (mesón o bodega).
- **Staff (Receptor)**: registra la devolución (`rutReceptor`, `fechaDevolucion`).
- **Staff (Revisor / Inventario)**: cuenta los componentes y sella la revisión (`rutRevisor`,
  `fechaRevision`); ver permisos en [3.3](#33-permisos-por-rol).

### Precondiciones

- Existe un `Prestamo` en **`'Activo'`** (o **`'Devuelto'`** pendiente de revisión).
- El `Ejemplar` asociado está **`'Prestado'`**.
- La devolución es **presencial**: el sansano entrega el juego físicamente al Staff.

### Flujo

```mermaid
sequenceDiagram
    autonumber
    actor Sa as Sansano
    actor S as Staff (Receptor)
    participant R as Revisor (Inventario)
    participant W as Panel (Préstamos #17 / Inventario #19)
    participant DB as Supabase

    Sa->>S: (1) Devuelve el juego (presencial)
    S->>W: (2) Abre el Préstamo 'Activo' (busca por QR del idEjemplar o rutSansano)
    W->>DB: (3) SELECT Prestamo 'Activo' + Ejemplar (idx_prestamo_estado, idx_ejemplar_estado)
    DB-->>W: (4) Préstamo y ejemplar 'Prestado'
    S->>W: (5) Registra la devolución
    W->>DB: (6) Transacción: Prestamo → 'Devuelto' (fechaDevolucion = now(), rutReceptor = S), Ejemplar → 'Para revisar'
    DB-->>W: (7) Devuelto, ejemplar 'Para revisar' (pendiente de conteo)
    R->>W: (8) Revisa la devolución (cuenta componentes contra el inventario del Juego)
    W->>DB: (9) SELECT Prestamo 'Devuelto' + estadoCompletitud esperado del ejemplar
    alt Completo
        W->>DB: (10) Prestamo → 'Cerrado' (fechaRevision, rutRevisor), Ejemplar → 'En bodega', estadoCompletitud 'Completo'
        DB-->>W: (11) Revisión OK, ejemplar disponible en bodega
        W-->>R: (12) Inventario al día (disponible para nuevas solicitudes)
    else Faltan piezas o dañado
        W->>DB: (13) Prestamo → 'Cerrado' (fechaRevision), estadoCompletitud 'Incompleto' + comentarios, Ejemplar → 'En bodega'
        DB-->>W: (14) Ejemplar en bodega marcado 'Incompleto' (la decisión de retirarlo se gestiona en 2. Inventario)
        W-->>R: (15) Aviso de faltantes (baja/retiro en 2. Inventario)
    end
```

### Transiciones de estado involucradas

| Entidad | Transición |
|---|---|
| `Prestamo.estadoPrestamo` | `'Activo'` → **`'Devuelto'`** (recepción) → **`'Cerrado'`** (revisión) |
| `Ejemplar.estadoEjemplar` | `'Prestado'` → **`'Para revisar'`** (devolución, para actualizar completitud); **`'Para revisar'`** → **`'En bodega'`** (revisión, siempre) |
| `Ejemplar.estadoCompletitud` | Se actualiza en la revisión: **`'Completo'`** o **`'Incompleto'`** (con `comentarios`); el retiro del inventario, si corresponde, se gestiona en 2. Inventario |

### Notas

- **Recepción separada de la revisión**: al devolverse, `Prestamo` pasa a `'Devuelto'` y el ejemplar
  a `'Para revisar'` **para actualizar su completitud**; al finalizar la revisión **siempre** vuelve a
  `'En bodega'` (completo o incompleto) y cierra el préstamo (`'Cerrado'`). El `'Para revisar'` no
  retiene el ejemplar: si se decide **retirar el juego del inventario**, eso es un flujo aparte
  (2. Inventario), no parte de la devolución. Se guarda `fechaDevolucion`/`rutReceptor` y luego
  `fechaRevision`/`rutRevisor`, cumpliéndose `fechaRetiro ≤ fechaDevolucion ≤ fechaRevision`
  (validado por los tests del seed).
- **Ritmo del mesón**: en junta ([1.3](#13-préstamo-en-juntas-masivas-cajero)) el ejemplar también
  pasa por `'Para revisar'` → `'En bodega'` al terminar; la revisión puede resolverse al instante
  (conteo rápido del mismo Staff) pero el estado se registra igual.
- **Revisor distinto al receptor (ideal)**: separar a quien recibe de quien cuenta inventario reduce
  el error humano; en el mesón pueden coincidir por velocidad.
- **Otras salidas del ejemplar**: en la revisión también puede determinarse `'Perdido'` (no se
  devolvió o se perdió) o `'Con su dueño'` (si `esExterno` y vuelve a su propietario); esos casos se
  gestionan vía la edición del ejemplar de [2.1](#21-creaciónedición-de-un-juego-y-ejemplar): el caso
  externo (`'Con su dueño'`) en [2.3](#23-juegos-externos) y su impacto métrico en
  [4.2](#42-métricas-rápidas-dashboard).

### Referencias

Issue [#17](https://github.com/lyoss-usm/Plataforma-CdRS/issues/17) (devoluciones del cajero) y
[#19](https://github.com/lyoss-usm/Plataforma-CdRS/issues/19) (Gestión de Inventario). El ciclo de
vida con estados estrictos (En bodega, Prestado, "Por contar") proviene del RFC (Requisitos
Funcionales, sección Administrativo).

# 2. Flujos de Inventario

Flujos que gestionan el catálogo interno y su despliegue: alta/edición de Juegos y Ejemplares,
autocompletado desde la API de BGG (con carátulas almacenadas en Supabase Storage), el tratamiento
de Juegos Externos y la lectura/despliegue del catálogo al público. Se apoyan en la división de
responsabilidades vigente: **el proxy BGG escribe/enriquece**, **Supabase Storage (bucket público
`ludoteca`) sirve las imágenes** y **la base de datos solo guarda la ruta relativa** en
`"Juego".pathImagen`.

## 2.1 Creación/Edición de un Juego y Ejemplar

Gestiona el **catálogo interno físico**: alta y edición de `Juego`s, de sus `Ejemplar`es (cada uno
identificado por el QR que genera el sistema) y su **eliminación**. Lo ejecuta el Staff con permiso de **inventario**
(Senior/Directivo) desde `/admin/inventario`
([#19](https://github.com/lyoss-usm/Plataforma-CdRS/issues/19)). Como un juego base y una expansión se
solicitan igual ([1.1](#11-solicitudes-web)), aquí **también se tratan igual**: una expansión es solo
un `Juego` con `tipo = 'Expansión'` e `idJuegoBase` apuntando a su juego base. El enriquecimiento con
datos de la API de BGG (carátulas incluidas) se cubre en [2.2](#22-auto-completado-desde-bgg).

### Participantes

- **Staff (Senior/Directivo)**: administra juegos, ejemplares y su eliminación; permiso de inventario
  según [3.3](#33-permisos-por-rol).
- **Sistema**: Supabase — las validaciones viven en la capa de datos (CHECK, triggers y FK
  `ON DELETE RESTRICT`), no en el formulario.

### Precondiciones

- Staff autenticado con rol que permita **inventario** (Senior o Directivo); el guard de `/admin/*` y
  las políticas RLS restringen el acceso ([#7](https://github.com/lyoss-usm/Plataforma-CdRS/issues/7),
  [3.3](#33-permisos-por-rol)).
- Para un `Juego` tipo `'Expansión'`: `idJuegoBase` debe existir y apuntar a un `'Juego base'`
  (lo valida `trg_validar_juego_base`).
- Para un `Ejemplar`: el `Juego` ya existe; el `idEjemplar` (PK) lo **genera el sistema** (no se
  ingresa a mano, ver Notas).
- Para **eliminar**: el registro no debe tener referencias en la DB (todas las FK son
  `ON DELETE RESTRICT`).

### Flujo

```mermaid
sequenceDiagram
    autonumber
    actor S as Staff (Senior/Directivo)
    participant W as Panel admin (Inventario #19)
    participant DB as Supabase

    S->>W: (1) Entra a /admin/inventario (guard: sesión + rol con permiso de inventario)
    W->>DB: (2) SELECT Juegos paginado (idx_juego_tipo) con su disponibilidad (idx_ejemplar_juego_estado)
    DB-->>W: (3) Página N de Juegos con resumen de sus Ejemplares
    S->>W: (4) Abre la ficha de un Juego (o Alta nuevo)
    W->>DB: (5) SELECT Juego por idJuego + sus Ejemplares (idx_ejemplar_juego_estado)
    alt Alta/Edición de Juego
        S->>W: (6) Ingresa datos (tipo base/expansión y, si aplica, el idJuegoBase)
        W->>DB: (7) INSERT/UPDATE Juego (CHK chk_juego_base_expansion, trg_validar_juego_base: idJuegoBase debe ser base y no cambiar tipo con expansiones, nombreJuego único)
        DB-->>W: (8) Juego guardado (se muestra en el catálogo ya, marcado 'no disponible' si aún no tiene Ejemplares)
    else Alta de Ejemplares
        S->>W: (9) Agrega un Ejemplar al Juego (no escribe el id, lo genera el sistema)
        W->>DB: (10) Sistema genera el idEjemplar (PK única) e INSERT Ejemplar (idJuego, estado inicial 'En bodega', completitud 'Completo', esExterno)
        DB-->>W: (11) Ejemplar creado (disponible para solicitudes)
        W-->>S: (12) Muestra el QR generado para imprimir y pegar en la caja
    else Edición de Ejemplar
        S->>W: (13) Actualiza estado/completitud/situación/comentarios (p. ej. 'Para revisar', 'Perdido', 'Con su dueño')
        W->>DB: (14) UPDATE Ejemplar (estadoEjemplar manual de inventario, 'Prestado' solo por 1.2/1.3)
        DB-->>W: (15) Ejemplar actualizado
    else Eliminar (físico, solo sin referencias)
        S->>W: (16) Elimina un Juego o Ejemplar sin uso
        W->>DB: (17) Chequea dependencias (FK RESTRICT: Ejemplar→Juego, Solicitud→Ejemplar e idExpansion, Prestamo→Solicitud, Juego.idJuegoBase→Juego)
        alt Sin referencias
            DB-->>W: (18) DELETE procede (el juego/ejemplar desaparece del catálogo)
        else Hay referencias (historial)
            DB-->>W: (19) DELETE bloqueado por RESTRICT, la baja con historial se gestiona por otra vía (ver Notas)
        end
    end
```

### Eliminar un Juego o Ejemplar

La eliminación **física** solo es posible cuando el registro no tiene referencias en la DB:

- `Ejemplar` → `Juego`: un `Juego` con ejemplares no se borra.
- `Solicitud` → `Ejemplar` (y → `idExpansion`) y `Prestamo` → `Solicitud`: un `Ejemplar` con
  solicitudes/préstamos no se borra.
- `Juego.idJuegoBase` → `Juego` (FK recursiva): un `Juego` que es juego base de expansiones no se
  borra, y esa expansión tampoco sin antes eliminar su referencia.

En la práctica el borrado queda para registros **recién creados o sin uso** (p. ej. un ejemplar
ingresado por error). La UI debe anticipar el rechazo chequeando dependencias y mostrando el motivo,
además de pedir confirmación; la DB es la que manda (error `RESTRICT`).

### Transiciones de estado involucradas

| Entidad | Transición |
|---|---|
| `Juego` | Alta/edición de ficha; no tiene estados propios. Un `'Juego base'` **no cambia de tipo** si tiene expansiones (trigger) |
| `Ejemplar.estadoEjemplar` | Alta → **`'En bodega'`**; transiciones **manuales de inventario**: `'Para revisar'`, `'Perdido'`, `'Con su dueño'`, `'En bodega'`. `'Prestado'` **no** se edita a mano (solo [1.2](#12-préstamos-general)/[1.3](#13-préstamo-en-juntas-masivas-cajero)) |
| `Ejemplar.estadoCompletitud` | `'Completo'` ↔ `'Incompleto'` (edición aquí o revisión de [1.4](#14-devolución-y-revisión)) |

### Notas

- **Validaciones en la capa de datos**: `chk_juego_base_expansion` (coherencia `tipo` ↔
  `idJuegoBase`), `trg_validar_juego_base` (bloquea cambiar el `tipo` de un juego base que tiene
  expansiones y exige que `idJuegoBase` sea un `'Juego base'`, con `FOR SHARE` para evitar cambios
  concurrentes) y `nombreJuego` UNIQUE.
- **`idEjemplar` generado por el sistema**: el QR no se "registra" ni se escribe a mano: si la PK
  viniera de datos del usuario podría romper el `UNIQUE`. El sistema **genera** el `idEjemplar`
  (PK) y **genera/muestra el QR** para que el Staff lo imprima y lo pegue en la caja; ese mismo QR es
  la llave de identificación posterior en el mesón ([1.3](#13-préstamo-en-juntas-masivas-cajero)) y
  la devolución ([1.4](#14-devolución-y-revisión)).
- **Visibilidad en catálogo**: el catálogo público **lista todos los `Juego`**s, incluidos los
  recién creados sin `Ejemplar`es, marcándolos **`no disponible`** (0 ejemplares en bodega). El
  indicador `disponible` se deriva de `EXISTS` de un `Ejemplar` `'En bodega'`
  ([2.4](#24-lectura-y-despliegue-de-catálogo)).
- **`esExterno`**: indica si el ejemplar es propiedad del club (`false`) o está prestado al club
  (`true`, con dueño externo); la gestión de dueños y del estado `'Con su dueño'` se detalla en
  [2.3](#23-juegos-externos).
- **`'Prestado'` no se edita a mano**: nace solo de los flujos de préstamo ([1.2](#12-préstamos-general),
  [1.3](#13-préstamo-en-juntas-masivas-cajero)). Desde inventario se gestionan `'En bodega'`,
  `'Para revisar'`, `'Perdido'` y `'Con su dueño'`.
- **Eliminar vs. retirar**: con historial (solicitudes/préstamos) no hay `DELETE` posible; la "baja"
  (excluir del catálogo desplegado en [2.4](#24-lectura-y-despliegue-de-catálogo) sin destruir el
  histórico) no está definida en el modelo actual — **decisión pendiente** de validar con el Club de
  Rol, análoga a la nota del trigger en [1.1](#11-solicitudes-web).
- **Paginación y búsqueda**: el listado usa `idx_juego_tipo`/`idx_ejemplar_juego_estado` y la misma
  normalización `normalizar_texto` del catálogo ([2.4](#24-lectura-y-despliegue-de-catálogo)).

### Referencias

Issue [#19](https://github.com/lyoss-usm/Plataforma-CdRS/issues/19) (Gestión de Inventario) — el
CRUD completo (Crear/Leer/Actualizar/Borrar) y la modificación de datos obtenidos de BGG son
criterios de esta historia —, [#16](https://github.com/lyoss-usm/Plataforma-CdRS/issues/16) (épica
administrativa) y [#7](https://github.com/lyoss-usm/Plataforma-CdRS/issues/7) (Auth/RLS).

## 2.2 Auto-completado desde BGG

Automatiza el **alta y el enriquecimiento de la ficha** de un `Juego` a partir de la API de
**BoardGameGeek (BGG)**, evitando el captura tecleada y manteniendo el catálogo al día con el mínimo
esfuerzo manual (RFC). Toda petición externa pasa por el **proxy BGG**
([#8](https://github.com/lyoss-usm/Plataforma-CdRS/issues/8)): una API Route del servidor que
centraliza las llamadas a BGG (evita CORS, normaliza las respuestas y aplica redundancia local),
con un **fallback** cuando BGG no responde. Se apoya en la división de responsabilidades de esta
sección: **el proxy escribe/enriquece**, **Supabase Storage (bucket público `ludoteca`) sirve las
imágenes** y **la DB guarda solo `pathImagen` (ruta relativa)**.

### Participantes

- **Staff (Senior/Directivo)**: busca juegos en BGG, selecciona el resultado y completa/ajusta la
  ficha ([3.3](#33-permisos-por-rol)).
- **Proxy BGG (servidor)**: ruta `/api/bgg/search` y `/api/bgg/[id]`; normaliza (p. ej.
  `fast-xml-parser`), consulta la DB local primero y upsert tras obtener datos.
- **API BoardGameGeek**: proveedor externo de datos del juego.
- **Supabase**: DB (persistencia del upsert) y Storage (carátulas).

### Precondiciones

- Staff autenticado con permiso de **inventario** (Senior/Directivo); guard y RLS de
  `/admin/*` ([#7](https://github.com/lyoss-usm/Plataforma-CdRS/issues/7)).
- El proxy tiene configuradas las credenciales/endpoint de BGG (`/api/bgg/*`,
  [#8](https://github.com/lyoss-usm/Plataforma-CdRS/issues/8)).
- La DB local es la **fuente de verdad** primaria: se consulta antes que BGG y "gana" cuando BGG
  está caído (redundancia local del RFC).

### Flujo

```mermaid
sequenceDiagram
    autonumber
    actor S as Staff (Senior/Directivo)
    participant W as Panel admin (Inventario #19)
    participant P as Proxy BGG (/api/bgg, #8)
    participant BGG as API BoardGameGeek
    participant DB as Supabase (DB + Storage)

    S->>W: (1) Alta/edición de un Juego y activa la búsqueda en BGG
    W->>P: (2) GET /api/bgg/search (nombre, normalizado)
    P->>DB: (3) Verifica primero en la DB local (redundancia, si está lo devuelve sin tocar BGG)
    alt No está en la DB local
        P->>BGG: (4) Consulta sugerencias a BGG
        BGG-->>P: (5) Lista de coincidencias (XML)
        P->>P: (6) Normaliza (fast-xml-parser) a un DTO tipado
        P-->>W: (7) Sugerencias (nombre, año, idBGG)
        S->>W: (8) Selecciona la sugerencia (o pega un idBGG)
        W->>P: (9) GET /api/bgg/[id] para el detalle
        alt Respuesta en tiempo (<= 3 s)
            P->>BGG: (10) Consulta el detalle en BGG
            BGG-->>P: (11) XML con ficha completa (jugadores, duración, edad, peso, carátula)
            P->>P: (12) Extrae la URL de la carátula y normaliza
            P->>DB: (13) Upsert del Juego en la DB local con los datos BGG
            P->>DB: (14) Descarga la carátula a Storage 'ludoteca' y escribe pathImagen (ruta relativa)
            DB-->>P: (15) Juego enriquecido persistido
            P-->>W: (16) Ficha autocompletada (el Staff puede corregirla, ver Confirmaciones)
        else BGG lento o caído (> 3 s)
            P-->>W: (17) Fallback: devuelve lo que haya en la DB local (stale-while-revalidate)
            S->>W: (18) Completa la ficha a mano (2.1) o reintenta luego
        end
    end
```

> [!NOTE]
> **Fallback**: el umbral del proxy es **3 segundos** de espera a BGG (criterio de
  [#8](https://github.com/lyoss-usm/Plataforma-CdRS/issues/8)); al
> superarlo se sirven los datos locales (que pueden estar desactualizados) y el Staff termina la
> ficha manualmente ([2.1](#21-creaciónedición-de-un-juego-y-ejemplar)).

### Transiciones de estado involucradas

| Entidad | Transición |
|---|---|
| `Juego` | Enriquecimiento de ficha (datos BGG persistidos localmente); sin estados propios |
| `Juego.pathImagen` | Ruta relativa a la carátula guardada en Storage (nunca URL externa de BGG) |

### Notas

- **Centralización y CORS**: el navegador **nunca** habla con BGG directo; todo pasa por `/api/bgg/*`
  (proxy) para evitar CORS, centralizar el parseo y poder fallar a la DB local.
- **Redundancia local**: los datos de BGG se **persisten en la DB** (upsert) — el catálogo queda
  funcional sin conexión a la API (requisito no funcional del RFC). Toda búsqueda **verifica primero
  la DB local**.
- **Normalización**: el XML de BGG se mapea a un DTO tipado (apareable con los schemas de
  `src/lib/schemas/juego.ts`): jugadores min/max, duración, edad, calificación, **peso → dificultad**
  y links (manual/video).
- **Carátula vía Storage**: el proxy **extrae la URL de imagen** de BGG, la almacena en el bucket
  público `ludoteca` y guarda solo `pathImagen` (ruta relativa) en la DB; el CDN/Storage la sirve (la
  base no depende del dominio externo).
- **Datos editables**: los datos obtenidos de BGG **no son solo-lectura**; el Staff puede corregir la
  ficha desde [2.1](#21-creaciónedición-de-un-juego-y-ejemplar) (criterio de
  [#19](https://github.com/lyoss-usm/Plataforma-CdRS/issues/19): "modificar los datos obtenidos de la
  API de BGG").
- **Sin dependencia aún**: el proxy no está implementado (no hay dependencia XML/BGG en
  `package.json`); esta es la descripción del diseño objetivo de
  [#8](https://github.com/lyoss-usm/Plataforma-CdRS/issues/8).

### Referencias

Issue [#8](https://github.com/lyoss-usm/Plataforma-CdRS/issues/8) (Proxy de Datos BGG),
[#19](https://github.com/lyoss-usm/Plataforma-CdRS/issues/19) (Inventario: modificar datos BGG),
[#7](https://github.com/lyoss-usm/Plataforma-CdRS/issues/7) (Auth/RLS) y el RFC (enriquecimiento con
BGG + redundancia local + métrica de tiempo de respuesta).

## 2.3 Juegos Externos

Gestiona los ejemplares **propiedad de terceros** prestados al club (p. ej. juegos aportados por socios
o invitados): se administran desde inventario con el resto del catálogo ("Catálogo físico y juegos
externos con dueño"), se prestan y devuelven **igual que los del club** y, cuando el dueño los pide de
vuelta, se marcan `'Con su dueño'`. El indicador `esExterno` (`false` = propiedad del club, `true` =
prestado al club) define la procedencia; **no** altera el flujo de préstamo.

### Participantes

- **Staff (Senior/Directivo)**: marca `esExterno`, indica el dueño y mueve el ejemplar a
  `'Con su dueño'` / `'En bodega'` desde el panel de inventario ([2.1](#21-creaciónedición-de-un-juego-y-ejemplar)).
- **Dueño externo**: tercero que presta el juego al club y puede pedirlo de vuelta.
- **Ejemplar**: registro con `esExterno` y estado `'En bodega'` / `'Con su dueño'`.

### Precondiciones

- Staff autenticado con permiso de **inventario** (Senior/Directivo); guard y RLS de `/admin/*`
  ([#7](https://github.com/lyoss-usm/Plataforma-CdRS/issues/7)).
- El `Ejemplar` existe (se crea o edita en [2.1](#21-creaciónedición-de-un-juego-y-ejemplar)).

### Flujo

```mermaid
sequenceDiagram
    autonumber
    actor S as Staff (Senior/Directivo)
    participant W as Panel admin Inventario (#19)
    participant E as Ejemplar (esExterno)

    alt Alta o edición del ejemplar (2.1)
        S->>W: (1) Crea el Juego/Ejemplar y activa 'esExterno' (true)
        S->>W: (2) Indica quién es el dueño (campo aún por definir, ver Notas)
        W->>E: (3) INSERT/UPDATE Ejemplar con esExterno=true, estado 'En bodega'
    else Ejemplar del club que pasa a ser externo
        S->>W: (4) Marca 'esExterno'=true sobre un Ejemplar existente (2.1)
    end
    E-->>S: (5) El externo se presta y devuelve como cualquier copia (1.2/1.3/1.4)
    S->>W: (6) El dueño lo pide de vuelta, Staff lo marca 'Con su dueño' (manual)
    W->>E: (7) UPDATE ejemplar estadoEjemplar='Con su dueño' (no disponible)
    alt El juego vuelve al club
        S->>W: (8) Staff lo revisa y lo marca 'En bodega' (sigue siendo esExterno)
        W->>E: (9) UPDATE 'En bodega' (queda disponible otra vez)
    else El dueño lo retira definitivamente
        S->>W: (10) Eliminación del Ejemplar sin referencias (2.1) o queda en 'Con su dueño'
    end
```

### Transiciones de estado involucradas

| Entidad | Transición |
|---|---|
| `Ejemplar.esExterno` | `false` → `true` solo desde inventario ([2.1](#21-creaciónedición-de-un-juego-y-ejemplar)); no cambia durante préstamos |
| `Ejemplar.estadoEjemplar` | Manual de inventario: `'En bodega'` ↔ `'Con su dueño'`; el préstamo sigue [1.2](#12-préstamos-general)/[1.3](#13-préstamo-en-juntas-masivas-cajero) y la devolución [1.4](#14-devolución-y-revisión) |

### Notas

- **Campo de dueño pendiente**: el criterio de
  [#19](https://github.com/lyoss-usm/Plataforma-CdRS/issues/19) ("indicar quién es el dueño") y el esquema actual
  solo tienen `esExterno` BOOLEAN — **no existe columna del dueño**. Decisión pendiente de validar
  con el Club de Rol: agregar una referencia a `Sansano` (p. ej. `idDueño`, requerida si
  `esExterno`), un texto libre o un FK a una tabla de personas externas.
- **No distingue al prestar**: la plataforma presta y devuelve el externo exactamente como una copia
  del club ([1.2](#12-préstamos-general), [1.3](#13-préstamo-en-juntas-masivas-cajero) y [1.4](#14-devolución-y-revisión)); `esExterno` solo informa la procedencia y no bloquea disponibilidad.
- **`'Con su dueño'`**: transición manual del Staff en inventario; la copia no está disponible para
  préstamo. Mientras esté en esa estado no participa en `disponible` del catálogo (mismo criterio que
  `'Prestado'`/`'Perdido'`/`'Para revisar'`).
- **Retiro definitivo**: si el dueño no vuelve a prestarlo, se elimina el `Ejemplar` (DELETE físico
  solo sin referencias, [2.1](#21-creaciónedición-de-un-juego-y-ejemplar)) o queda `'Con su dueño'` conservando historial y métricas
  ([4.2](#42-métricas-rápidas-dashboard)); la "baja" con historial es decisión pendiente
  ([2.1](#21-creaciónedición-de-un-juego-y-ejemplar)).
- **RLS/roles**: solo Senior/Directivo ven y editan `esExterno`/dueño; el público nunca ve al dueño.

### Referencias

Issue [#19](https://github.com/lyoss-usm/Plataforma-CdRS/issues/19) (criterio "Externo" + dueño),
[#7](https://github.com/lyoss-usm/Plataforma-CdRS/issues/7) (Auth/RLS), el RFC (inventario físico) y
[2.1](#21-creaciónedición-de-un-juego-y-ejemplar) para la edición/eliminación de ejemplares.

## 2.4 Lectura y Despliegue de Catálogo

Es la **cara pública** del catálogo: la lectura/exposición de los `Juego` del inventario a usuarios
que **no inician sesión**, con disponibilidad, detalles, búsqueda y filtros paginados. Es el punto de
partida de [1.1](#11-solicitudes-web) y corresponde a
[#3](https://github.com/lyoss-usm/Plataforma-CdRS/issues/3) (Catálogo de Juegos, criterios ya
implementados: carga e interacción en < 2 s, búsqueda sin mayúsculas/acentos, paginación
server-side). El despliegue es **de solo lectura**: la única escritura pública es la creación de
`Solicitud` ([1.1](#11-solicitudes-web)); toda lectura se canaliza por la **RPC
`buscar_catalogo`**, no por acceso directo a las tablas.

### Participantes

- **Sansano (público)**: navega `/catalogo` sin autenticación, filtra y pide "Cargar más".
- **Servidor (SvelteKit)**: `+page.server.ts` (carga inicial SSR) y `GET /api/catalogo`
  (filtros y paginación), ambos a través de `obtenerCatalogo`.
- **Supabase**: RPC `public.buscar_catalogo` (única vía de lectura pública, anon key) y bucket
  público `ludoteca` con las carátulas (src directo del navegador).
- **Componentes Svelte 5**: `GameCard` (reutiliza el renderizado de disponibilidad) y
  `CatalogFilters`.

### Precondiciones

- La RPC `buscar_catalogo` existe y está habilitada para `anon`/`authenticated` (REVOKE de PUBLIC +
  `GRANT EXECUTE`, `SECURITY DEFINER`, `STABLE`).
- El bucket público `ludoteca` está configurado (`config.toml`: `public = true`, 1 MiB, solo
  `image/jpeg`/`image/png`) y `pathImagen` apunta a un objeto suyo.
- Sin requisitos de sesión: el navegador usa la **anon key**, la misma con la que [1.1](#11-solicitudes-web)
  escribe la `Solicitud`.

### Flujo

```mermaid
sequenceDiagram
    autonumber
    actor U as Sansano (web, sin sesión)
    participant W as Web pública (catálogo #3)
    participant A as API /api/catalogo (SvelteKit)
    participant DB as Supabase (RPC buscar_catalogo)

    U->>W: (1) Entra a /catalogo
    W->>A: (2) SSR: 1ª página sin filtros (obtenerCatalogo)
    A->>DB: (3) POST rpc/buscar_catalogo (anon key, p_nombre='', offset=0, limit=10)
    DB-->>A: (4) Página de Juegos + disponible (EXISTS Ejemplar 'En bodega', idx_ejemplar_juego_estado) + total (count(*) OVER ())
    A-->>W: (5) CatalogPage { juegos, total, hayMas }
    W->>W: (6) Render GameCard (badge Disponible/No disponible, imagen con src=pathImagen del bucket ludoteca)
    opt Filtros (debounce ~300 ms)
        U->>W: (7) Escribe/selecciona filtros (nombre, jugadores, duración, disponible, calificación, dificultad)
        W->>A: (8) GET /api/catalogo con filtros (el temporizador de 300 ms evita una petición por carácter, AbortController cancela la anterior)
        A->>DB: (9) buscar_catalogo con p_* (nombre normalizado + trigramas, rangos de jugadores/duración, disponible, dificultad)
        DB-->>A: (10) Página filtrada + total de la búsqueda
        A-->>W: (11) Reemplaza la lista (no acumula)
    end
    opt Cargar más (offset)
        U->>W: (12) Presiona "Cargar más" (visible si hayMas)
        W->>A: (13) GET /api/catalogo con offset += 10
        A->>DB: (14) buscar_catalogo con offset/limit siguientes
        DB-->>A: (15) Siguientes Juegos
        A-->>W: (16) Acumula la página al final de la lista
    end
```

### Transiciones de estado involucradas

| Entidad | Transición |
|---|---|
| `Juego` | **Ninguna**: lectura pura; no se modifica al leer |
| `Ejemplar` | **Ninguna**: `disponible` se **deriva** de `EXISTS` de un `'En bodega'` (no cambia nada) |

### Notas

- **Única vía pública de lectura**: `buscar_catalogo` está acotada (REVOKE de PUBLIC + GRANT a
  `anon`/`authenticated`) y devuelve una lista fija de columnas públicas: datos de la ficha,
  `disponible` y `total`. Nunca expone campos internos de inventario (`esExterno`, `situacion`,
  `comentarios`, `componentes`).
- **Disponibilidad derivada**: `disponible` = existe al menos un `Ejemplar` `'En bodega'` del juego
  (apoyado en `idx_ejemplar_juego_estado`). **No** distingue `'Completo'`/`'Incompleto'` (una copia
  incompleta igual marca "Disponible"; la coordinación por correo es de [1.1](#11-solicitudes-web)).
  Un juego sin ejemplares aparece **"No disponible"** ([2.1](#21-creaciónedición-de-un-juego-y-ejemplar)).
- **Búsqueda sin mayúsculas ni acentos**: `normalizar_texto` = `lower(unaccent())` (IMMUTABLE) + índice
  GIN de trigramas `idx_juego_nombre_normalizado_trgm` para búsquedas parciales `%texto%`.
- **Paginación y topes**: `limit` por defecto 10 y máximo 50 (la función lo acota con
  `LEAST/coalesce`); `offset ≥ 0`; el `total` viene de `count(*) OVER ()` sobre el catálogo **ya
  filtrado**. El límite `max_rows = 1000` de la API actúa de tope duro, al que nunca se llega.
- **Carga SSR y caché**: la primera página llega en el HTML de `/catalogo` (`+page.server.ts`,
  `prerender = false`); filtros y "Cargar más" usan `GET /api/catalogo`. El `AbortController` descarta
  respuestas obsoletas (evita carreras al cambiar filtros rápido).
- **Imágenes públicas**: `pathImagen` apunta a un objeto del bucket público `ludoteca`; el navegador
  lo descarga directo desde el CDN de Storage (sin pasar por la API), de ahí `public = true` en
  `config.toml`.
- **Expansiones se listan igual**: `tipo` e `idJuegoBase` se muestran sin distinción de flujo
  (coherente con [1.1](#11-solicitudes-web) y [2.1](#21-creaciónedición-de-un-juego-y-ejemplar)).
- **Consistencia con el código (decisión pendiente)**: el seed actual persiste en `pathImagen` la URL
  **absoluta** `{SUPABASE_URL}/storage/v1/object/public/ludoteca/<archivo>` y `GameCard` la usa tal
  cual; el diseño planteado en esta sección asume **ruta relativa** (estable entre ambientes).
  Pendiente de validar qué escribe el proxy BGG ([2.2](#22-auto-completado-desde-bgg)).
- **Rendimiento < 2 s**: criterio de [#3](https://github.com/lyoss-usm/Plataforma-CdRS/issues/3) cumplido (carga interactiva); las consultas se apoyan en los
  índices (`idx_juego_tipo`, `idx_juego_nombre_normalizado_trgm`, `idx_ejemplar_juego_estado`) y
  mantienen la métrica del RFC.

### Referencias

Issue [#3](https://github.com/lyoss-usm/Plataforma-CdRS/issues/3) (Catálogo de Juegos),
[#7](https://github.com/lyoss-usm/Plataforma-CdRS/issues/7) (Auth/RLS: anon key), la maqueta de
[#23](https://github.com/lyoss-usm/Plataforma-CdRS/issues/23) (vista pública), el RFC (interfaz
pública + búsqueda insensible a mayúsculas) y [1.1](#11-solicitudes-web) como punto de entrada del
préstamo.

# 3. Flujos de Administración (Usuarios y Moderación)

Flujos que gestionan el equipo humano del club y la seguridad del servicio: desde la invitación y
alta de nuevo staff, pasando por la asignación de permisos por rol, hasta el baneo temporal o
permanente de usuarios. Se respaldan en el [Modelo de Datos](https://github.com/lyoss-usm/Plataforma-CdRS/wiki/Modelo-Base-de-Datos)
(`Cargo`, `Permiso` y `Suspension`) y en las políticas de Row Level Security descritas en el Core.

## 3.1 Gestión de Usuarios del Staff

Administra la **nómina del staff** (sansanos con `idCargo` no nulo, es decir que pertenecen al CdRS)
desde `/admin/miembros`: listarlos paginados, ver su ficha, modificar sus datos y cargo, **quitarle el
cargo** (dar de baja conservando historial) o **eliminar el registro** cuando no tiene referencias.
La invitación por correo y el alta de un nuevo integrante se cubren en
[3.2](#32-invitación-y-alta-de-nuevo-staff); la matriz de permisos de cada cargo está en
[3.3](#33-permisos-por-rol). La gestiona el **Directivo**
([#20](https://github.com/lyoss-usm/Plataforma-CdRS/issues/20): "Como Directivo quiero invitar, modificar
y eliminar usuarios del staff"); Junior y Senior solo ven la nómina
([3.3](#33-permisos-por-rol), [admin.ts](https://github.com/lyoss-usm/Plataforma-CdRS/blob/main/src/lib/data/admin.ts)).

### Participantes

- **Directivo**: lista, edita, reasigna cargos, da de baja o elimina staff.
- **Staff gestionado**: `Sansano` con cargo; afectado por los cambios (acceso y permisos efectivos).
- **Sistema**: Supabase — Auth (cuenta del staff, `authUserId`) y DB con RLS (la edición exige el
  permiso del cargo vía la función de staff de [3.3](#33-permisos-por-rol)).

### Precondiciones

- Directivo autenticado; el guard de `/admin/*` y las **políticas RLS** (función que distingue
  Junior/Senior/Directivo, [3.3](#33-permisos-por-rol)) restringen edición y eliminación
  ([#7](https://github.com/lyoss-usm/Plataforma-CdRS/issues/7)).
- El staff objetivo existe como `Sansano` con `idCargo` (si es nuevo, viene de
  [3.2](#32-invitación-y-alta-de-nuevo-staff)).
- Para **eliminar físicamente**: el registro no debe tener referencias (todas las FK de `Sansano`
  son `ON DELETE RESTRICT`).

### Flujo

```mermaid
sequenceDiagram
    autonumber
    actor D as Directivo
    participant W as Panel admin (Miembros #20)
    participant DB as Supabase (DB + RLS)

    D->>W: (1) Entra a /admin/miembros (guard: sesión + rol de staff)
    W->>DB: (2) SELECT staff paginado (Sansano con idCargo, idx_sansano_id_cargo)
    DB-->>W: (3) Página N del staff + "hay más"
    opt Búsqueda / filtros
        D->>W: (4) Filtra por nombre/correo (normalizar_texto) o cargo
        W->>DB: (5) SELECT filtrado + paginado
        DB-->>W: (6) Página filtrada
    end
    D->>W: (7) Abre la ficha de un staff
    W->>DB: (8) SELECT sansano + cargo + permisos del cargo (CargoPermiso) + acceso (authUserId)
    DB-->>W: (9) Detalle del staff (datos, cargo, permisos efectivos, historial resumido)
    opt Editar datos o cargo
        D->>W: (10) Modifica nombre/teléfono/correo o reasigna el cargo
        W->>DB: (11) UPDATE "Sansano" (UNIQUE correo/teléfono, cargo válido, permiso del Directivo)
        DB-->>W: (12) Staff actualizado (los permisos efectivos cambian vía CargoPermiso, ver 3.3)
    end
    opt Baja o eliminación
        D->>W: (13) Decide quitar del staff o eliminar
        alt Quitar cargo (baja con historial)
            W->>DB: (14) UPDATE Sansano idCargo = NULL (deja de operar paneles, conserva historial)
            DB-->>W: (15) Staff dado de baja
        else Eliminar registro
            W->>DB: (16) Chequea dependencias (Solicitud, Prestamo, Suspension por FK RESTRICT)
            alt Sin referencias
                DB-->>W: (17) DELETE procede (o el acceso se revoca en Auth y authUserId queda NULL)
            else Con historial
                DB-->>W: (18) DELETE bloqueado por RESTRICT
                W-->>D: (19) Aviso: aplicar la baja por cargo (paso 14, ver Notas)
            end
        end
    end
```

### Transiciones de estado involucradas

| Entidad | Transición |
|---|---|
| `Sansano.idCargo` | `NULL` → cargo (alta, [3.2](#32-invitación-y-alta-de-nuevo-staff)); cargo → otro cargo (reasignación); cargo → `NULL` (baja) |
| `Sansano.authUserId` | `NULL` → uuid al aceptar la invitación ([3.2](#32-invitación-y-alta-de-nuevo-staff)); → `NULL` al revocar/eliminar el acceso en Auth |
| `Sansano` (campos) | Edición de `nombreSansano`, `telefono`, `correoInstitucional`; **no** se editan `rutSansano`/`rolSansano` (PK e identidad) |
| `Cargo` / `Permiso` / `CargoPermiso` | No cambian aquí: la matriz de permisos se administra en [3.3](#33-permisos-por-rol) |

### Notas

- **Staff = sansano con cargo**: `idCargo` no nulo ⇒ pertenece al CdRS y opera los paneles; `NULL` ⇒
  miembro común. Es el mismo criterio que el panel usa para separar la nómina (Miembros) del público.
- **Quién puede gestionar**: solo Directivo edita/da de baja/elimina ([#20](https://github.com/lyoss-usm/Plataforma-CdRS/issues/20));
  la RLS exige el permiso del cargo evaluado en cada operación ([3.3](#33-permisos-por-rol),
  [#7](https://github.com/lyoss-usm/Plataforma-CdRS/issues/7)). Junior y Senior leen pero no escriben.
- **Eliminar vs. dar de baja**: el `DELETE` físico está limitado por las FK `RESTRICT` de `Sansano`
  (`Solicitud` → `rutSansano`, `Prestamo` → `rutPrestador`/`rutReceptor`/`rutRevisor`, `Suspension` →
  `rutSansano`/`rutModerador`). Con historial **no se elimina**: la **baja** se hace con
  `idCargo = NULL` (conserva historial, métricas de [4.2](#42-métricas-rápidas-dashboard) y deja de
  operar el panel). La **revocación del acceso** se logra eliminando/desactivando la cuenta en Supabase
  Auth (la FK de `authUserId` es `ON DELETE SET NULL`, el registro `Sansano` persiste).
- **Sin campo de "ex-staff"**: no existe un estado "retirado/baja con historial" en el esquema — la
  baja por cargo hace que el staff deje de aparecer en la nómina pero su historial queda. Decisión
  pendiente de validar con el Club de Rol si hace falta una marcación explícita (analogía con la nota
  "Eliminar vs. retirar" de [2.1](#21-creaciónedición-de-un-juego-y-ejemplar)).
- **Búsqueda sin mayúsculas**: el listado usa la misma normalización `normalizar_texto` (unaccent)
  del catálogo ([2.4](#24-lectura-y-despliegue-de-catálogo)) y **paginación obligatoria**
  (`max_rows = 1000` de tope duro); el índice de soporte es `idx_sansano_id_cargo`.
- **`rutSansano`/`rolSansano` inmutables**: son la PK y el ROL USM del sansano; si se crearon mal, se
  corrige con `createSansanoSchema` (recrear el registro), no editando la PK.
- **Cambio de cargo = cambio de permisos inmediato**: la RLS evalúa el cargo/permisos en cada consulta
  (`CargoPermiso`), así que reasignar cargo aplica/retira acceso al instante sin sesiones pendientes.
- **Rastro de cambios**: el esquema no tiene auditoría de ediciones de cargo; la traza indirecta son
  `rutPrestador`/`rutReceptor`/`rutRevisor` y `rutModerador`. Auditoría de cambios de cargo queda como
  mejora (ver RFC).

### Referencias

Issue [#20](https://github.com/lyoss-usm/Plataforma-CdRS/issues/20) (Gestión de Usuarios),
[#7](https://github.com/lyoss-usm/Plataforma-CdRS/issues/7) (Auth/RLS: guard y función de staff),
[#16](https://github.com/lyoss-usm/Plataforma-CdRS/issues/16) (épica administrativa), la maqueta de
[#24](https://github.com/lyoss-usm/Plataforma-CdRS/issues/24), la navegación definida en
[admin.ts](https://github.com/lyoss-usm/Plataforma-CdRS/blob/main/src/lib/data/admin.ts) y el RFC
(control de acceso por roles + búsqueda sin mayúsculas).

## 3.2 Invitación y Alta de nuevo Staff

Incorporar a un nuevo integrante al staff desde el panel: el **Directivo** lo invita **por su correo
institucional** ([#20](https://github.com/lyoss-usm/Plataforma-CdRS/issues/20)), asigna el **cargo
inicial** y, si el sansano aún no existe, ingresa su ficha básica directamente (RFC: "ingresar datos
de usuarios directamente en el panel administrativo"). El invitado acepta el enlace de **Supabase
Auth** (crea su contraseña), se autentica y el sistema enlaza su cuenta (`authUserId`) con el
`Sansano` recién cargado. Como no existe una tabla de invitaciones, el "pendiente" se modela como un
`Sansano` con cargo y `authUserId NULL`, y la invitación de Auth es el mecanismo de acceso. El resto
de la gestión (editar, reasignar cargo, dar de baja) ya está en [3.1](#31-gestión-de-usuarios-del-staff).

### Participantes

- **Directivo**: inicia la invitación (correo + cargo + datos si el sansano no existe).
- **Nuevo Staff**: recibe el correo, completa su registro y accede por primera vez.
- **Sistema**: Supabase **Auth** (invitación y sesión) y **DB/RLS** (ficha `Sansano` y permisos).

### Precondiciones

- Directivo autenticado con permiso de gestión de usuarios; guard y RLS de `/admin/*` y la gestión
  de [3.1](#31-gestión-de-usuarios-del-staff) ([#7](https://github.com/lyoss-usm/Plataforma-CdRS/issues/7),
  [3.3](#33-permisos-por-rol)).
- El correo es **institucional USM** (dominios de `correoInstitucionalSchema`) y **único** en `Sansano`.
- Si el sansano no existe: se disponen de su RUT/ROL, dígito verificador, nombre y teléfono
  (`createSansanoSchema`).
- El correo **no** tiene todavía una cuenta `auth` activa vinculada (de lo contrario ya opera el panel
  y solo se reasigna cargo en [3.1](#31-gestión-de-usuarios-del-staff)).

### Flujo

```mermaid
sequenceDiagram
    autonumber
    actor D as Directivo
    participant W as Panel admin (Miembros #20)
    participant DB as Supabase (RLS)
    participant A as Supabase Auth
    actor N as Nuevo Staff

    D->>W: (1) En "Miembros" presiona "Invitar staff"
    W->>W: (2) Formulario: correo institucional + cargo inicial
    opt Sansano no existe
        W->>W: (3) Ingresa RUT/ROL/dV, nombre y teléfono (RFC: datos en el panel)
    end
    W->>DB: (4) SELECT Sansano por correo/rut (createSansanoSchema si falta)
    alt Existe o se crea
        W->>DB: (5) INSERT/UPDATE Sansano con idCargo inicial, authUserId NULL
        DB-->>W: (6) Perfil de staff pendiente de acceso
    else El correo ya tiene cuenta activa
        W-->>D: (7) Aviso: cuenta ya activa, reasignar cargo en 3.1
    end
    W->>A: (8) auth.admin.inviteUserByEmail(correo) con link de invitación
    A-->>W: (9) Invitación enviada
    W-->>D: (10) Confirmación (el invitado recibe el correo)
    N->>A: (11) Abre el link, crea su contraseña y se autentica
    N->>W: (12) Ingresa a /admin (guard de sesión)
    W->>DB: (13) Vincula authUserId por correo institucional (idCargo ya asignado)
    DB-->>W: (14) Perfil de staff listo
    W-->>N: (15) Acceso según su cargo (RLS evalúa permisos, 3.3)
```

### Transiciones de estado involucradas

| Entidad | Transición |
|---|---|
| `Sansano` | Alta aquí si no existía (`createSansanoSchema`) con `idCargo` inicial y `authUserId NULL` |
| `Sansano.authUserId` | `NULL` → **uuid de Supabase Auth** al primer ingreso del invitado (vinculo por correo) |
| `Sansano.idCargo` | Fijado en la invitación; editable luego en [3.1](#31-gestión-de-usuarios-del-staff) (cambio de permisos inmediato) |
| `auth.users` | Creado por `inviteUserByEmail` → verificado al crear la contraseña del invitado |

### Notas

- **Invitación por correo, ficha en el panel**: el enlace de acceso lo envía Supabase Auth
  (`inviteUserByEmail`, invite-only según el RFC); los datos del `Sansano` los ingresa el Directivo
  cuando el integrante no existe todavía (coherente con la alta inmediata de [1.3](#13-préstamo-en-juntas-masivas-cajero)
  y con [3.1](#31-gestión-de-usuarios-del-staff)).
- **Sin tabla de invitaciones (decisión pendiente)**: el "pendiente" se infiere de un `Sansano` con
  cargo y `authUserId NULL`. No hay expiración ni reenvío rastreados: para reenviar se vuelve a llamar
  a `inviteUserByEmail` (Auth regenera el enlace). Si el Club quiere expiración/auditoría de
  invitaciones, hace falta una tabla `Invitacion` (pendiente de validar).
- **Correo ya activo**: si el correo ya tiene una cuenta Auth vinculada, no se invita: se reasigna el
  cargo en [3.1](#31-gestión-de-usuarios-del-staff). El `UNIQUE` de `correoInstitucional` y el dominio
  USM se validan en la capa de datos.
- **Vinculación al primer ingreso**: al entrar a `/admin`, el guard resuelve al `Sansano` por
  `correoInstitucional` = email de la sesión y actualiza `authUserId`; mientras `authUserId` sea
  `NULL` no opera ningún panel (RLS de [3.3](#33-permisos-por-rol)).
- **Seguridad (invite-only)**: la creación de usuarios de Auth solo ocurre vía `auth.admin` (service
  role, nunca el cliente); la aceptación usa el flujo estándar de Auth (link + contraseña)
  ([#7](https://github.com/lyoss-usm/Plataforma-CdRS/issues/7)).

### Referencias

Issue [#20](https://github.com/lyoss-usm/Plataforma-CdRS/issues/20) (criterio "invitar por correo"),
[#7](https://github.com/lyoss-usm/Plataforma-CdRS/issues/7) (Auth/RLS invite-only y guard de `/admin/*`),
[#16](https://github.com/lyoss-usm/Plataforma-CdRS/issues/16) (épica administrativa) y el RFC
("invite-only", delegar autenticación a Supabase Auth, ingreso de datos de usuarios en el panel).

## 3.3 Permisos por rol

Define **qué puede hacer cada Staff** en la plataforma. El modelo usa tres tablas: `Cargo`
(`Junior`, `Senior`, `Directivo`), `Permiso` (convención `recurso:accion`) y `CargoPermiso` (matriz
cargo ↔ permiso); el `Sansano.idCargo` (FK `Cargo` con `ON DELETE SET NULL`) determina los permisos
de una persona. Como el código es público, la **autoridad real es la DB**: el guard por ruta solo
filtra la navegación (UI refleja los módulos permitidos con `admin.ts`), y cada operación se valida
por **políticas RLS** con una función que resuelve `auth.uid()` → `Sansano.authUserId` → cargo →
permisos ([#7](https://github.com/lyoss-usm/Plataforma-CdRS/issues/7), RFC "delegar la autorización
a RLS").

### Matriz de permisos (diseño objetivo)

| Permiso | Junior | Senior | Directivo |
|---|---|---|---|
| `prestamos:junta` (cajero, [1.3](#13-préstamo-en-juntas-masivas-cajero)) | ✅ | ✅ | ✅ |
| `prestamos:general` (préstamos generales, [1.2](#12-préstamos-general)) | — | ✅ | ✅ |
| `solicitudes:atender` (panel de solicitudes web, [1.2](#12-préstamos-general)) | — | ✅ | ✅ |
| `inventario:editar` (alta/edición juegos y ejemplares, [2.1](#21-creaciónedición-de-un-juego-y-ejemplar)) | — | ✅ | ✅ |
| `inventario:eliminar` (DELETE físico, [2.1](#21-creaciónedición-de-un-juego-y-ejemplar)) | — | ✅ | ✅ |
| `prestamos:devolver` (devolución/revisión, [1.4](#14-devolución-y-revisión)) | ✅ | ✅ | ✅ |
| `usuarios:gestionar` (gestión de staff, [3.1](#31-gestión-de-usuarios-del-staff) y [3.2](#32-invitación-y-alta-de-nuevo-staff)) | — | — | ✅ |
| `moderacion:suspender` (baneos, [3.4](#34-baneo-de-usuarios-temporal-y-permanente)) | — | — | ✅ |
| `catalogo:leer` (catálogo público y nómina) | ✅ | ✅ | ✅ |

Los cargos son **inclusivos**: Senior incluye lo del Junior y Directivo incluye lo de todos.

### Participantes

- **Staff (Junior/Senior/Directivo)**: accede al panel según sus permisos.
- **Supabase Auth**: emite el token JWT (`auth.uid()`) de la sesión.
- **Supabase DB/RLS**: resuelve cargo/permisos y aplica las políticas por operación.
- **Directivo**: administra la matriz (`Cargo`, `Permiso`, `CargoPermiso`) — RFC: "configuración de
  permisos del staff".

### Precondiciones

- Existe una sesión válida (JWT de Supabase validado por el guard de `/admin/*`,
  [#7](https://github.com/lyoss-usm/Plataforma-CdRS/issues/7)).
- El `Sansano` de la sesión tiene `idCargo` no nulo y ese cargo está en la matriz.
- Las tablas `Cargo`/`Permiso`/`CargoPermiso` están pobladas (cargos Junior/Senior/Directivo con sus
  permisos) y `authUserId` de cada staff apunta a su usuario Auth ([3.2](#32-invitación-y-alta-de-nuevo-staff)).

### Flujo

```mermaid
sequenceDiagram
    autonumber
    actor U as Staff (sesión)
    participant W as Panel admin
    participant A as Supabase Auth (JWT)
    participant DB as Supabase (RLS)

    U->>W: (1) Accede a una ruta /admin/*
    W->>A: (2) Valida el token JWT de la sesión (hooks.server.ts)
    A-->>W: (3) Identidad auth.uid() válida
    W->>DB: (4) Resuelve el Sansano por authUserId → idCargo, impide acceso si authUserId NULL
    DB-->>W: (5) Perfil: idCargo + permisos del cargo (CargoPermiso + Permiso)
    alt Tiene el permiso de la ruta
        W-->>U: (6) Renderiza el panel: sidebar y acciones según admin.ts (solo módulos permitidos)
        opt Cada operación contra la DB
            U->>W: (7) Lee o escribe (atender sol. 1.2, cajero 1.3, inventario 2.1, moderación 3.4)
            W->>DB: (8) La policy RLS evalúa check_permiso('recurso:accion') por auth.uid()
            alt Permiso OK
                DB-->>W: (9) Datos o escritura permitida
            else Sin permiso
                DB-->>W: (10) Denegado (la política no matchea la operación pedida)
                W-->>U: (11) Muestra 403 / excluye el dato
            end
        end
    else Sin el permiso de la ruta
        W-->>U: (12) Error 403 amigable (guard, antes de renderizar)
    end
```

### Transiciones de estado involucradas

| Entidad | Transición |
|---|---|
| `Cargo` | CRUD (Directivo): alta/edición/eliminación de cargos; eliminar un cargo deja a sus sansanos con `idCargo NULL` (FK `SET NULL`) |
| `Permiso` | CRUD (Directivo): alta/edición/eliminación de permisos (`recurso:accion`) |
| `CargoPermiso` | Asignación/eliminación de permisos a un cargo (Directivo); efectos inmediatos en RLS |
| `Sansano.idCargo` | Carga la matriz del usuario; cambiar de cargo en [3.1](#31-gestión-de-usuarios-del-staff) actualiza el acceso al instante |

### Notas

- **Autoridad en la DB**: la función `check_permiso('recurso:accion')` (policy RLS) resuelve
  `auth.uid()` → `Sansano.authUserId` → `idCargo` → `CargoPermiso` → `Permiso.nombrePermiso`. El
  guard y la UI solo deciden qué se *ve*; **la DB decide qué se puede hacer** (el código es público,
  RFC).
- **Convención `recurso:accion`**: los nombres reales de permisos siguen ese patrón (p. ej.
  `inventario:editar` de los schemas); los valores del seed (`[SEED] recurso-XX:gestionar`) son
  ficticios y no reflejan la matriz final.
- **UI como espejo, no como control**: sidebar y `quickActions` de
  [admin.ts](https://github.com/lyoss-usm/Plataforma-CdRS/blob/main/src/lib/data/admin.ts) filtran por
  rol; esconder un ítem **no** autoriza a quien lo tiene oculto, ni bloquear por UI reemplaza la RLS.
  Incluso sin botón visible, un `INSERT`/`SELECT` sin permiso será rechazado por la política.
- **Público (anon)**: sin `idCargo` no hay admin; la anon key solo ejecuta `buscar_catalogo`
  ([2.4](#24-lectura-y-despliegue-de-catálogo)) y el `INSERT` acotado de `Solicitud`
  ([1.1](#11-solicitudes-web)); nunca ve inventario interno.
- **Rendimiento de la evaluación**: resolver permisos en cada query tiene costo; conviene cachear el
  cargo/permisos por petición en el servidor (p. ej. `set_config` o claims del JWT) sin dejar de
  evaluar la policy por query (defensa en profundidad). Coherente con el < 2 s del RFC.
- **Cambios inmediatos**: al estar la RLS viva, editar `CargoPermiso` o reasignar el cargo
  ([3.1](#31-gestión-de-usuarios-del-staff)) se refleja en la siguiente operación, sin sesiones
  pendientes.
- **Eliminar un cargo**: `Sansano.idCargo` es FK `ON DELETE SET NULL`; borrar un cargo deja a esas
  personas sin staff (no se borran sus datos). El borrado de cargos/permisos en uso debe validarse con
  el Club (analogía con la baja de [2.1](#21-creaciónedición-de-un-juego-y-ejemplar)).

### Referencias

Issue [#7](https://github.com/lyoss-usm/Plataforma-CdRS/issues/7) (Auth/RLS y "función que distinga
Junior/Senior/Directivo"), [#16](https://github.com/lyoss-usm/Plataforma-CdRS/issues/16) (épica
administrativa), la navegación de
[admin.ts](https://github.com/lyoss-usm/Plataforma-CdRS/blob/main/src/lib/data/admin.ts), los schemas
[administracion.ts](https://github.com/lyoss-usm/Plataforma-CdRS/blob/main/src/lib/schemas/administracion.ts)
y el RFC (control de acceso por roles segmentando Directivos, Senior, Junior).

## 3.4 Baneo de Usuarios (temporal y permanente)

Sancionar a un usuario con mal uso del servicio: el **Directivo** aplica un baneo **temporal** o
**permanente** desde Moderación (`/admin/miembros?tab=moderacion`,
[#21](https://github.com/lyoss-usm/Plataforma-CdRS/issues/21)). El registro es una `Suspension`
(`fechaInicio`, `fechaTermino` **NULL = permanente**, `razon` obligatoria y `rutModerador`). El
bloqueo se aplica **en la capa de datos** (policy RLS o trigger sobre el `INSERT` de `Solicitud`),
por lo que vale **igual para la web ([1.1](#11-solicitudes-web)) que para el mesón**
([1.3](#13-préstamo-en-juntas-masivas-cajero)) y para cualquier cliente
(criterio de [#21](https://github.com/lyoss-usm/Plataforma-CdRS/issues/21)); la UI solo comunica el
rechazo.

### Participantes

- **Directivo (Moderador)**: aplica, levanta y consulta suspensiones (`rutModerador`).
- **Usuario sancionado**: `Sansano` con una o más `Suspension`; sigue existiendo y conserva su
  historial, solo no puede generar nuevas solicitudes.
- **Sistema**: Supabase — DB con la política/trigger que bloquea el `INSERT` de `Solicitud` si hay una
  `Suspension` activa.

### Precondiciones

- Directivo autenticado con el permiso `moderacion:suspender`
  ([3.3](#33-permisos-por-rol), [admin.ts](https://github.com/lyoss-usm/Plataforma-CdRS/blob/main/src/lib/data/admin.ts)).
- El usuario objetivo existe como `Sansano`; se ingresa `razon` (NOT NULL) y, para baneos temporales,
  la `fechaTermino`.
- El bloqueo está implementado en la capa de datos (política RLS o trigger sobre `Solicitud`), no en
  la interfaz ([#7](https://github.com/lyoss-usm/Plataforma-CdRS/issues/7), [#21](https://github.com/lyoss-usm/Plataforma-CdRS/issues/21)).

### Flujo

```mermaid
sequenceDiagram
    autonumber
    actor D as Directivo (Moderador)
    participant W as Panel admin (Moderación #21)
    participant DB as Supabase (DB)
    actor U as Usuario (sansano)

    D->>W: (1) Entra a Moderación (guard: sesión + permiso moderacion:suspender)
    W->>DB: (2) SELECT usuarios paginado + suspensiones vigentes (idx_suspencion_sansano_fecha_fin)
    DB-->>W: (3) Lista de usuarios con su estado de suspensión
    D->>W: (4) Abre la ficha de un usuario y decide sancionar o levantar
    alt Banea temporal
        D->>W: (5) Ingresa fechaTermino (hasta cuándo) + razón
        W->>DB: (6) INSERT Suspension (rutSansano, rutModerador, fechaInicio = now(), fechaTermino, razon)
        DB-->>W: (7) Baneo activo (el rango cubre now())
    else Banea permanente
        D->>W: (8) Ingresa la razón (fechaTermino NULL)
        W->>DB: (9) INSERT Suspension (rutSansano, rutModerador, fechaInicio = now(), fechaTermino NULL, razon)
        DB-->>W: (10) Baneo permanente activo
    else Levanta el baneo (o vence)
        D->>W: (11) Quita el baneo antes de tiempo
        W->>DB: (12) UPDATE Suspension fechaTermino = now() (historiza el fin)
        DB-->>W: (13) Ya no hay suspensión activa
    end
    U->>W: (14) Intenta solicitar (formulario web 1.1 o mesón 1.3)
    W->>DB: (15) INSERT Solicitud evaluado por RLS/trigger (suspension_activa del rutSansano)
    alt Suspensión activa
        DB-->>W: (16) INSERT rechazado (la política no matchea)
        W-->>U: (17) Mensaje de rechazo (el mismo aviso en web y en mesón)
    else Sin suspensión activa
        DB-->>W: (18) Solicitud aceptada (continúa en 1.1 o 1.3)
    end
```

### Transiciones de estado involucradas

| Entidad | Transición |
|---|---|
| `Suspension` | Alta con `INSERT` (temporal con `fechaTermino`, permanente con `fechaTermino NULL`); fin/levantamiento con `UPDATE fechaTermino = now()`. **No hay columna de estado**: la vigencia se evalúa por el rango de fechas |
| `Solicitud` | El `INSERT` se **bloquea** mientras exista una `Suspension` activa del `rutSansano` (capa de datos); no se altera el flujo en `Ejemplar`/`Prestamo` |

### Notas

- **Suspensión activa**: `fechaInicio <= now() AND (fechaTermino IS NULL OR fechaTermino > now())`,
  evaluación apoyada en `idx_suspencion_sansano_fecha_fin`. Los registros vencidos o levantados quedan
  como historial (auditoría con `razon`, `rutModerador` y fechas), no se borran.
- **Capa de datos, no la UI**: el rechazo lo produce una política RLS (o trigger) sobre el `INSERT` de
  `Solicitud`; es válido para la web, el mesón y cualquier cliente futuro
  ([#21](https://github.com/lyoss-usm/Plataforma-CdRS/issues/21)). Los pasos
  "Verifica Suspension" del mesón ([1.3](#13-préstamo-en-juntas-masivas-cajero), paso 8) y de la web
  ([1.1](#11-solicitudes-web), paso 12) son solo UX: la DB manda.
- **Evaluación sin leak de datos**: para que la anon key (web, [1.1](#11-solicitudes-web)) pueda ser
  rechazada sin poder leer `Suspension`, la comprobación debe vivir en una **función `SECURITY
  DEFINER`** (`suspension_activa(rut)`) que la política invoque; las tablas de moderación nunca se
  exponen al público.
- **Alcance del bloqueo**: solo impide **nuevas solicitudes** de préstamo; no cancela préstamos
  activos ni elimina historial (criterio de
  [#21](https://github.com/lyoss-usm/Plataforma-CdRS/issues/21): "el baneo impide realizar solicitudes... tanto
  presenciales como por la web").
- **Levantar / re-baneo**: levantar un baneo = `fechaTermino = now()` (se mantiene el registro como
  histórico); un nuevo baneo tras expirar genera un nuevo `INSERT` con sus propias fechas y razón.
- **Baneo inmutable a futuro**: `fechaInicio` siempre se inserta como `now()`; no hay baneos
  programados (el "temporal" se expresa con `fechaTermino`, no con `fechaInicio`).
- **Permisos**: solo Directivo (`moderacion:suspender`, [3.3](#33-permisos-por-rol)); el resto del
  staff no ve el tab de Moderación.

### Referencias

Issue [#21](https://github.com/lyoss-usm/Plataforma-CdRS/issues/21) (Moderación),
[#7](https://github.com/lyoss-usm/Plataforma-CdRS/issues/7) (RLS sobre `Solicitud` y anon key),
[#16](https://github.com/lyoss-usm/Plataforma-CdRS/issues/16) (épica administrativa), el RFC
(moderación y prevención del mal uso) y la navegación de
[admin.ts](https://github.com/lyoss-usm/Plataforma-CdRS/blob/main/src/lib/data/admin.ts).

# 4. Flujos de Datos (Exportables)

Flujos que transforman los datos operativos de la plataforma en insumos externos y vistas rápidas:
la exportación a CSV para análisis con herramientas como NumPy/Pandas y las métricas rápidas del
panel. Reutilizan la misma información de las secciones 1 y 3 sin escribir sobre ella.

## 4.1 Exportación de Datos a CSV

Convierte los datos operativos de la plataforma en archivos CSV para análisis externos
(NumPy/Pandas). Lo ejecuta el **Directivo** desde el panel (botón "Exportar" en Inicio,
[#22](https://github.com/lyoss-usm/Plataforma-CdRS/issues/22)); las métricas rápidas de apoyo se ven
en [4.2](#42-métricas-rápidas-dashboard).

### Datasets (1 archivo por dataset)

| Dataset | Fila por | Origen | Columnas |
|---|---|---|---|
| Préstamos | Préstamo | `Prestamo` | fechaRetiro, fechaDevolucion, fechaRevision, **duración (derivada)**, estadoPrestamo, tipoDocumento, rutPrestador, juego + idEjemplar, comentarios |
| Solicitudes | Solicitud | `Solicitud` | fechaSolicitud, fechaSeleccionada, estadoSolicitud, rutSansano, juego + copia, idExpansion |
| Inventario | Ejemplar | `Ejemplar` + `Juego` | juego (nombre, tipo), idEjemplar, estadoEjemplar, completitud, esExterno, situación |
| Nómina | Sansano con cargo | `Sansano` + `Cargo` | nombre, RUT/ROL, correo, teléfono, cargo |

### Formato

- UTF-8 **sin BOM**, header en snake_case (español), fechas ISO-8601, comillas RFC 4180; una fila por
  registro. Los IDs técnicos (idPréstamo, idSolicitud, idEjemplar, rutSansano) van como llaves de
  join, nunca en lugar del nombre humanizado.
- La **duración** del préstamo (fechaDevolucion − fechaRetiro) es una columna derivada del dataset
  Préstamos.
- Solo lectura: cada exportación es una consulta nueva, no escribe sobre las tablas.

### Notas

- Moderación (Suspensiones) queda fuera del MVP de exportación.
- Guard de `/admin/*` con sesión + rol ([#7](https://github.com/lyoss-usm/Plataforma-CdRS/issues/7));
  el Directivo dispara la exportación desde el panel.

### Referencias

Issues [#22](https://github.com/lyoss-usm/Plataforma-CdRS/issues/22) (Exportación) y
[#16](https://github.com/lyoss-usm/Plataforma-CdRS/issues/16) (épica).

## 4.2 Métricas Rápidas (dashboard)

Vista resumida del estado operativo del club en Inicio/Home. **Solo lectura**, derivadas del modelo
(secciones 1–3), sin escribir sobre él. Se definen junto a la exportación
[#22](https://github.com/lyoss-usm/Plataforma-CdRS/issues/22).

### KPIs (tarjetas numéricas con sparkline de 7 días)

| KPI | Valor | Fuente |
|---|---|---|
| Préstamos activos | Conteo `Prestamo` estado `'Activo'` | [1.2](#12-préstamos-general)/[1.3](#13-préstamo-en-juntas-masivas-cajero) |
| Solicitudes pendientes | Conteo `Solicitud` `'Pendiente'` (+ vencidas en sublínea) | [1.1](#11-solicitudes-web)/[1.2](#12-préstamos-general) |
| Ejemplares disponibles | `'En bodega'` / total de ejemplares (con contador de externos) | [2.1](#21-creaciónedición-de-un-juego-y-ejemplar)/[2.3](#23-juegos-externos) |
| Devueltos por revisar | `Ejemplar` estado `'Para revisar'` | [1.4](#14-devolución-y-revisión) |

### Top 5 más prestados

Los 5 juegos (base o expansión) con más préstamos en los últimos 30 días y su conteo
(Préstamo → Solicitud → Ejemplar → Juego, `fechaRetiro` dentro del rango).

### Notas

- Sparkline: préstamos creados por día (últimos 7 días).
- Historial de métricas, comparativas y exportación de métricas quedan fuera del MVP (futuras épicas).

### Referencias

Issues [#22](https://github.com/lyoss-usm/Plataforma-CdRS/issues/22) y
[#16](https://github.com/lyoss-usm/Plataforma-CdRS/issues/16) (épica).

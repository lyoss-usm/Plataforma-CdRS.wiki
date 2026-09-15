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
catálogo ([#3](https://github.com/lyoss-usm/Plataforma-CdRS/issues/3)), **elige un ejemplar
disponible** y completa el formulario ([#4](https://github.com/lyoss-usm/Plataforma-CdRS/issues/4)).
Su único efecto es crear una `Solicitud` en estado **Pendiente**; atenderla (convertirla en
préstamo) ya pertenece al flujo de Préstamos General ([1.2](#12-préstamos-general)).

### Participantes

- **Sansano (público)**: navega el catálogo, elige ejemplar(es) y envía el formulario.
- **Sistema**: Supabase (base de datos).

### Precondiciones

- El Juego solicitado tiene al menos un `Ejemplar` con `estadoEjemplar = 'En bodega'`.
- El solicitante elige **el ejemplar concreto** (y la expansión, si aplica) antes de enviar.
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
    U->>W: (9) Selecciona un Juego → abre el selector de ejemplares disponibles
    W->>DB: (10) SELECT copias 'En bodega' del Juego (y de la Expansión si aplica)
    DB-->>W: (11) Copias disponibles
    U->>W: (12) Elige idEjemplar (obligatorio) e idExpansion (opcional)
    U->>W: (13) Completa formulario: contacto, fechaSeleccionada, términos
    W->>W: (14) Valida formato (RUT/ROL con dígito verificador, correo, teléfono)
    W->>DB: (15) El INSERT de la Solicitud se evalúa contra una Suspension activa (policy RLS/trigger, idx_suspencion_sansano_fecha_fin) → rechazo si existe
    W->>DB: (16) Crea/actualiza el Sansano si no existe (createSansanoSchema)
    W->>DB: (17) INSERT Solicitud → 'Pendiente' (idEjemplar, idExpansion?, fechaSeleccionada, fechaSolicitud = now())
    DB-->>W: (18) Solicitud creada
    W-->>U: (19) Confirmación + botón deshabilitado (anti-duplicado)
```

### Transiciones de estado involucradas

| Entidad | Transición |
|---|---|
| `Solicitud.estadoSolicitud` | → Pendiente (aquí solo nace; Aprobada/Rechazada/Vencida se ven en 1.2) |
| `Ejemplar.estadoEjemplar` | Sin cambios (sigue 'En bodega' hasta que el préstamo se realiza) |

### Notas

- **Catálogo paginado**: se listan TODOS los Juegos con su indicador de disponibilidad
  (`EXISTS` de un Ejemplar 'En bodega', apoyado en el índice `idx_ejemplar_juego_estado`). Nunca se
  sirve una operación que devuelva todos los registros de golpe (`max_rows = 1000` de la API actúa
  de tope duro).
- **Filtros server-side con debounce**: nombre (`ILIKE` + `unaccent`, insensible a mayúsculas y
  acentos) y propiedades combinables; el debounce evita una petición por cada carácter.
- **Selección de ejemplar**: el selector solo muestra copias `'En bodega'`. La `Solicitud` guarda
  el `idEjemplar` elegido (y el `idExpansion` opcional), no un "cualquier copia".
- **Concurrencia (race)**: una `Solicitud` Pendiente **no reserva** el ejemplar; varios usuarios
  pueden elegir la misma copia. Eso se resuelve al atender ([1.2](#12-préstamos-general)): el Staff que
  procesa la solicitud puede **cambiar el ejemplar** y **ver todas las copias** del
  juego/expansión solicitados.
- No requiere autenticación: escribe con la anon key y políticas RLS de solo escritura acotadas a la
  creación de `Solicitud` ([#7](https://github.com/lyoss-usm/Plataforma-CdRS/issues/7)).
- **Baneo en la capa de datos**: el rechazo por `Suspension` activa se aplica en el `INSERT` de la
  `Solicitud` (policy RLS o trigger), no como validación del cliente; la UI únicamente comunica el
  rechazo ([#7](https://github.com/lyoss-usm/Plataforma-CdRS/issues/7),
  [#21](https://github.com/lyoss-usm/Plataforma-CdRS/issues/21)).
- **Validación ya implementada en la DB**: el trigger `fn_validar_solicitud` exige que el
  `idEjemplar` corresponda a un `'Juego base'` y que, si se pide expansión, esta sea del mismo juego
  base; el formulario no repite esa regla (Supabase decide rechazar el `INSERT`). Complementa al
  `CHECK chk_juego_base_expansion` sobre `Juego` (ver [2.1](#21-creaciónedición-de-un-juego-y-ejemplar)).
- El botón de envío queda **deshabilitado** tras el envío exitoso ([#4](https://github.com/lyoss-usm/Plataforma-CdRS/issues/4)).

### Referencias

Issues [#3](https://github.com/lyoss-usm/Plataforma-CdRS/issues/3) (Catálogo),
[#4](https://github.com/lyoss-usm/Plataforma-CdRS/issues/4) (Formulario de solicitud),
[#7](https://github.com/lyoss-usm/Plataforma-CdRS/issues/7) (Auth/RLS),
[#18](https://github.com/lyoss-usm/Plataforma-CdRS/issues/18) (Cambio de ejemplar al atender),
[#21](https://github.com/lyoss-usm/Plataforma-CdRS/issues/21) (Suspensiones) y maquetas de
[#23](https://github.com/lyoss-usm/Plataforma-CdRS/issues/23).

## 1.2 Préstamos General

Es el flujo **canal presencial/base** que convierte en préstamo real lo que nace como `Solicitud`
Pendiente en [1.1](#11-solicitudes-web) (o lo descarta). Lo ejecuta el **Staff Senior/Directivo** desde
`/admin/solicitudes`; al atender, el sistema cambia automáticamente el estado del juego a **Prestado**
([#18](https://github.com/lyoss-usm/Plataforma-CdRS/issues/18)). Aquí también se resuelve la
**concurrencia (race)** de la copia elegida en la web: el staff puede **reasignar un ejemplar**.

### Participantes

- **Staff (Senior/Directivo)**: atendió la solicitud, confirma/cambia el ejemplar y crea el préstamo.
- **Sansano (indirecto)**: su solicitud quedó Pendiente; debe presentarse el día agendado.
- **Sistema**: Supabase — transición atómica de `Solicitud` + `Ejemplar` + `Prestamo`.

### Precondiciones

- Staff autenticado con rol **Senior o Directivo** (ver [3.3](#33-permisos-por-rol)); el guard de
  `/admin/*` y las políticas RLS restringen el acceso ([#7](https://github.com/lyoss-usm/Plataforma-CdRS/issues/7)).
- Existe una `Solicitud` en estado **Pendiente** y su `fechaSeleccionada` es la fecha de retiro
  agendada; si ya pasó, quedó **Vencida** y no se atiende.
- El ejemplar solicitado (o el que se elija al reasignar) está **`'En bodega'`**.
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
    W->>DB: (8) SELECT datos del sansano + juego y ejemplar(es) solicitados
    DB-->>W: (9) Detalle + demás copias 'En bodega' del mismo juego/expansión
    opt Copia original ya no disponible (race de 1.1)
        S->>W: (10) Reasigna idEjemplar / idExpansion por otra copia 'En bodega'
    end
    S->>W: (11) Decide **atender** o **descartar**
    alt Atender
        W->>DB: (12) Transacción: Solicitud → 'Aprobada', Ejemplar base y expansión → 'Prestado', INSERT Prestamo 'Activo' (fechaRetiro, rutPrestador)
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
| `Ejemplar.estadoEjemplar` | `'En bodega'` → **`'Prestado'`** (la copia base y la expansión, si aplica) |
| `Prestamo.estadoPrestamo` | Nace en **`'Activo'`** con `fechaRetiro` y `rutPrestador`; Devuelto/Cerrado se ven en [1.4](#14-devolución-y-revisión) |

### Notas

- **Solo Senior/Directivo** atienden solicitudes web; el Junior queda limitado a junta
  ([3.3](#33-permisos-por-rol), [#18](https://github.com/lyoss-usm/Plataforma-CdRS/issues/18)).
- **Reasignación de ejemplar**: resuelve la race de [1.1](#11-solicitudes-web); nadie "reserva" la copia
  al solicitar, por lo que al atender se puede confirmar/cambiar por otra copia `'En bodega'` del
  mismo juego/expansión.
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

## 1.4 Devolución y Revisión

# 2. Flujos de Inventario

Flujos que gestionan el catálogo interno y su despliegue: alta/edición de Juegos y Ejemplares,
autocompletado desde la API de BGG (con carátulas almacenadas en Supabase Storage), el tratamiento
de Juegos Externos y la lectura/despliegue del catálogo al público. Se apoyan en la división de
responsabilidades vigente: **el proxy BGG escribe/enriquece**, **Supabase Storage (bucket público
`portadas`) sirve las imágenes** y **la base de datos solo guarda la ruta relativa** en
`"Juego".pathImagen`.

## 2.1 Creación/Edición de un Juego y Ejemplar

## 2.2 Auto-completado desde BGG

## 2.3 Juegos Externos

## 2.4 Lectura y Despliegue de Catálogo

# 3. Flujos de Administración (Usuarios y Moderación)

Flujos que gestionan el equipo humano del club y la seguridad del servicio: desde la invitación y
alta de nuevo staff, pasando por la asignación de permisos por rol, hasta el baneo temporal o
permanente de usuarios. Se respaldan en el [Modelo de Datos](https://github.com/lyoss-usm/Plataforma-CdRS/wiki/Modelo-Base-de-Datos)
(`Cargo`, `Permiso` y `Suspension`) y en las políticas de Row Level Security descritas en el Core.

## 3.1 Gestión de Usuarios del Staff

## 3.2 Invitación y Alta de nuevo Staff

## 3.3 Permisos por rol

## 3.4 Baneo de Usuarios (temporal y permanente)

# 4. Flujos de Datos (Exportables)

Flujos que transforman los datos operativos de la plataforma en insumos externos y vistas rápidas:
la exportación a CSV para análisis con herramientas como NumPy/Pandas y las métricas rápidas del
panel. Reutilizan la misma información de las secciones 1 y 3 sin escribir sobre ella.

## 4.1 Exportación de Datos a CSV

## 4.2 Métricas Rápidas (dashboard)
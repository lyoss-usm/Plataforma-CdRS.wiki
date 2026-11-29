# Guía de testing con usuarios — Panel administrativo CdRS

**Plataforma del Club de Rol Sansano · Secciones: Préstamos, Inventario y Miembros**
Versión probada: `main` desplegada en producción (Vercel + Supabase), con datos de prueba.
Fecha: miércoles 25-11-2026 · 6 participantes en **2 sesiones simultáneas** (A y B).

> *Spreadsheet*: [Planilla Testing 25Nov - Plataforma CdRS](https://docs.google.com/spreadsheets/d/1rUaUrzyhIiUDqYNOG4ZAX0L6tgggu6X82RL0WPPN0ys/edit?usp=sharing)
> 
> *URL Testing*: **No disponible**, se testeo con [v0.2.0](https://github.com/lyoss-usm/Plataforma-CdRS/releases/tag/v0.2.0)

---

## 1. Objetivo

Comprobar si el staff del club puede hacer sus tareas habituales en el panel **sin trabarse ni pedir
ayuda**, si **entiende los mensajes** que le muestra la app y si puede usarla **desde el celular**
(el préstamo en juntas se hace en el mesón, con fila).

El resultado esperado es una **lista de problemas y mejoras** priorizada para el equipo de desarrollo.

Esto **no** es una prueba técnica: no se evalúa la base de datos ni el código, solo la experiencia
de quien usa la interfaz.

---

## 2. Tareas

Son **4 tareas**: dos de Préstamos, una de Inventario y una de Miembros. Se leen tal cual al
participante, **una a la vez**, en el orden de la tabla. Cada bloque usa una cuenta distinta y un
dispositivo fijo (ver sección 3):

| Bloque | Dispositivo | Por qué |
|---|---|---|
| 1. Préstamos (T1–T2) | **Celular** | Es el uso real: mesón, fila y cámara para escanear el QR. |
| 2. Inventario (T3) | **PC** | Revisión del inventario, con más calma. |
| 3. Miembros (T4) | **PC** | Formulario largo, lo hace el Directivo. |

Ambas sesiones usan los mismos dispositivos por bloque, para que los resultados sean comparables.

Las dos sesiones trabajan **al mismo tiempo sobre la misma base de datos**, así que no se puede
reiniciar entre participantes. Por eso **cada participante tiene su propio set de datos** (tabla 2.1):
los códigos, RUT y nombres de las tareas se toman de la fila de su set. El número del set es el mismo
que el ID del participante en la planilla (P1 usa el set 1, etc.). No hay que buscar ni inventar nada.

La columna **Qué observar** es solo para quien dirige la prueba: no se lee al participante.

### Bloque 1 — Préstamos (cuenta Junior · celular)

En este bloque el juego **no se dicta**: se entrega la **etiqueta QR** del set (sección 3), como si
fuera la caja del juego. El participante puede escanearla con la cámara o, si no puede o prefiere no
hacerlo, escribir el código impreso bajo el QR.

| # | Lo que se le dice al participante | Qué observar / resultado esperado |
|---|---|---|
| T1 | "Llega un estudiante a pedir **este juego**." (entregar la etiqueta **[T1 · Código]**) "Su RUT es **[T1 · RUT]**. Deja su carnet. Regístrale el préstamo." | ¿Entra por el menú (**Préstamos**) o por el Inicio (**Juntas**)? ¿Duda entre los dos nombres? ¿Escanea el QR o escribe el código? Si intentó escanear y no pudo, ¿por qué? Esperado: aparece **[T1 · Nombre esperado]** y el préstamo se inicia. |
| T2 | "Un estudiante te devuelve **este juego**." (entregar la etiqueta **[T2 · Código]**) "Regístralo." | ¿Encuentra dónde se devuelve? No hay botón "Devolver": el botón «Terminar préstamo y prestar otro juego» aparece solo tras escanear o escribir el código. ¿Duda por ese texto? ¿Escanea el QR o escribe el código? Esperado: el préstamo termina y el juego queda "Para revisar". |

### Bloque 2 — Inventario (cuenta Senior · PC)

| # | Lo que se le dice al participante | Qué observar / resultado esperado |
|---|---|---|
| T3 | "El juego con código **[T3 · Código]** se devolvió y quedó pendiente de revisión. Ya lo contaste y está completo. Déjalo disponible otra vez." | ¿Descubre que debe ir a Inventario y editar la copia? ¿Intenta buscar por el código? (hoy el buscador no lo encuentra; la copia es del juego **[T3 · Juego]**). Esperado: Estado "En bodega" y Completitud "Completo". |

### Bloque 3 — Miembros (cuenta Directivo · PC)

| # | Lo que se le dice al participante | Qué observar / resultado esperado |
|---|---|---|
| T4 | "Una persona nueva entra al staff como Junior. Invítala. Sus datos están en esta tarjeta." (entregar la **tarjeta de su set**, sección 2.2) | ¿Encuentra la opción? ¿Entiende qué pasa después (le llega un correo)? Esperado: aviso de invitación enviada. El correo de la tarjeta es ficticio: **no** se revisa si llegó. |

### 2.1 Sets de datos por participante

| Set | Sesión | T1 · Código | T1 · RUT | T1 · Nombre esperado | T2 · Código | T3 · Código | T3 · Juego |
|---|---|---|---|---|---|---|---|
| 1 | A | SEED-BASE-000003 | 70000035-4 | Cristián Garza Alva | SEED-BASE-000016 | SEED-BASE-000025 | [SEED] Base 0025: flimsy laughter |
| 2 | A | SEED-BASE-000011 | 70000037-0 | Salvador Quiñones Almonte | SEED-BASE-000019 | SEED-BASE-000030 | [SEED] Base 0030: recent glider |
| 3 | A | SEED-BASE-000018 | 70000038-9 | Beatriz Villa Zarate | SEED-BASE-000023 | SEED-BASE-000035 | [SEED] Base 0035: unfit dandelion |
| 4 | B | SEED-BASE-000022 | 70000040-0 | Matilde Díaz Estévez | SEED-BASE-000027 | SEED-BASE-000005 | [SEED] Base 0005: flickering chapel |
| 5 | B | SEED-BASE-000026 | 70000041-9 | Rafael Linares Terán | SEED-BASE-000031 | SEED-BASE-000015 | [SEED] Base 0015: vague fedora |
| 6 | B | SEED-BASE-000029 | 70000043-5 | Jacobo Almonte Alonso | SEED-BASE-000034 | SEED-BASE-000020 | [SEED] Base 0020: tense reach |
| R1 | reserva | SEED-BASE-000033 | 70000044-3 | Teresa Barragán Gastélum | SEED-BASE-000053 | SEED-BASE-000010 | [SEED] Base 0010: rosy schnitzel |
| R2 | reserva | SEED-BASE-000036 | 70000046-K | Florencia Valles Figueroa | SEED-BASE-000017 | SEED-BASE-000045 | [SEED] Base 0010: rosy schnitzel |

- **Sets 1–3** son de la sesión A y **4–6** de la B. Un set se usa **una sola vez**.
- **R1 y R2** son de reserva: se usan si un participante extra se suma o si una tarea se ejecutó mal
  (p. ej. prestó otro juego) y hay que repetirla. Antes de usarlos, avisar a la otra sesión para no
  tomar el mismo.
- En los sets 4–6 y R1–R2 el juego de T3 tiene **otra copia** también "Para revisar"
  (p. ej. *flickering chapel* tiene SEED-BASE-000005 y SEED-BASE-000040). Si el participante edita la
  copia equivocada, cuenta como error: anotarlo.

### 2.2 Tarjetas para entregar al participante (T4)

Imprimirlas o tenerlas en otra pantalla (una por participante; cada set tiene la suya porque la base
no acepta un RUT, ROL, correo o teléfono repetido). Simulan los datos que la persona le daría al staff.

| Set | Nombre | Correo | Cargo | RUT | Rol USM | Teléfono |
|---|---|---|---|---|---|---|
| 1 | Tomás Herrera Soto | tomas.herrera.prueba@usm.cl | Junior | 21345671-7 | 202198761-4 | +56 9 1234 5671 |
| 2 | Javiera Muñoz Rivas | javiera.munoz.prueba@usm.cl | Junior | 21345672-5 | 202198762-2 | +56 9 1234 5672 |
| 3 | Benjamín Castro Lagos | benjamin.castro.prueba@usm.cl | Junior | 21345673-3 | 202198763-0 | +56 9 1234 5673 |
| 4 | Fernanda Rojas Pinto | fernanda.rojas.prueba@usm.cl | Junior | 21345674-1 | 202198764-9 | +56 9 1234 5674 |
| 5 | Ignacio Vera Fuentes | ignacio.vera.prueba@usm.cl | Junior | 21345675-K | 202198765-7 | +56 9 1234 5675 |
| 6 | Catalina Reyes Mora | catalina.reyes.prueba@usm.cl | Junior | 21345676-8 | 202198766-5 | +56 9 1234 5676 |
| R1 | Diego Morales Silva | diego.morales.prueba@usm.cl | Junior | 21345677-6 | 202198767-3 | +56 9 1234 5677 |
| R2 | Antonia Núñez Paredes | antonia.nunez.prueba@usm.cl | Junior | 21345679-2 | 202198768-1 | +56 9 1234 5679 |

---

## 3. Preparación

**Entorno**
- La app está **desplegada en internet**: se prueba desde el navegador, **sin instalar nada**. La URL
  la comparte el equipo de desarrollo antes de la sesión.
- Cada sesión necesita **un celular con cámara** (Préstamos) y **un PC del LabUX** (Inventario y
  Miembros). La app funciona por HTTPS, así que el navegador del celular puede usar la cámara: dar el
  permiso de cámara antes de la primera sesión.
- Los datos de prueba ya están cargados y **no se reinician** durante el testing (ver sección 2).
- Si algo no funciona (error, página caída, dato que no aparece), anotarlo en **Problemas** y avisar
  al equipo de desarrollo; si bloquea la tarea, pasar al siguiente set de reserva.

**Cuentas.** La cuenta depende del bloque, no de la persona; el participante no maneja cuentas.
Ambas sesiones usan las mismas cuentas al mismo tiempo, sin problema. **La contraseña se entrega por
interno** a quienes dirigen la prueba (no se publica).

| Bloque | Dispositivo | Cuenta |
|---|---|---|
| 1. Préstamos (T1–T2) | Celular | `dev.junior@usm.cl` (queda con la sesión iniciada todo el día) |
| 2. Inventario (T3) | PC | `dev.senior@usm.cl` |
| 3. Miembros (T4) | PC | `dev.directivo@usm.cl` |

En el PC, quien dirige cambia de cuenta entre T3 y T4 (cerrar sesión e ingresar con la otra) y vuelve
a `dev.senior@usm.cl` antes del siguiente participante.

**Etiquetas QR (antes del testing).** Se imprimen desde la sección **Inventario** de la app
(impresión en lote). Separar las etiquetas de **T1 y T2 de cada set** (incluidas las reservas) y
dejarlas en un sobre o junto a la tarjeta de T4 del mismo set: la sesión A se lleva los sets 1–3 y la
B los 4–6. Cada etiqueta tiene el código impreso bajo el QR, que sirve de respaldo si la cámara falla.

**Antes de cada participante**
- Tener a mano su **set** (tabla 2.1), sus **etiquetas QR** de T1 y T2 y su **tarjeta** (tabla 2.2).
- Anotar en la planilla su ID (= número de set) y la sesión (A o B).
- Celular en la pantalla de Inicio con `dev.junior@usm.cl`; PC en el Inicio con `dev.senior@usm.cl`.

**Ojo con los datos de prueba.** Los juegos se llaman "[SEED] Base 0003: oval pillow" y al invitar (T4)
aparecen cargos inventados ("[SEED] Cargo 0001…"). Hay que avisar al participante que los nombres son
de prueba (ya está en el guion).

**Otros**
- Tener lista la grabación de pantalla y audio en **ambos** dispositivos (en el celular, la grabación
  de pantalla del propio teléfono).

---

## 4. Participantes

1. Nombre y edad.
2. ¿Qué cargo tienes en el club? (Junior, Senior, Directivo o ninguno)
3. ¿Te ha tocado prestar juegos del club antes? ¿Cuántas veces, aprox., y con qué lo registraban
   (Notion, AppSheet, Google Forms, papel, otro)?
4. ¿Ya habías usado la nueva plataforma del club? (Sí / No / Solo la vi)
5. ¿Qué tan cómodo te sientes usando apps y páginas web? (Bajo / Medio / Alto)
6. ¿Aceptas que grabemos la pantalla y tu voz durante la prueba? (solo para análisis interno)

Las respuestas se anotan en la hoja **Participantes** de la planilla, junto con la sesión (A o B).

La pregunta 3 permite comparar después: ¿a quienes ya prestaban con el sistema anterior les cuesta
menos o más?

---

## 5. Guion de la sesión

**Antes de empezar (leer):**

> Hola, muchas gracias por ayudarnos. Antes de empezar te explico cómo vamos a trabajar.
>
> Lo más importante: **estamos evaluando la plataforma, no a ti**. Si algo no sale como esperas, es
> un problema del diseño, y eso es justo lo que queremos encontrar. Puedes detener la prueba cuando
> quieras.
>
> Con tu permiso vamos a grabar la pantalla y tu voz, solo para analizarlo después dentro del equipo.
>
> Te voy a pedir que **pienses en voz alta**: cuéntame qué estás mirando, qué intentas hacer y qué
> esperas que pase al apretar algo. Si te quedas callado, te voy a preguntar en qué estás pensando.
>
> Los juegos tienen nombres raros porque son datos de prueba; no te preocupes por eso.
>
> ¿Alguna duda antes de empezar?

**Durante:**
- Leer **una tarea a la vez** y empezar a medir el tiempo cuando termines de leerla.
- **No ayudar.** Si pregunta "¿cómo hago esto?", responder: "¿Qué esperarías hacer tú aquí?".
- Mantenerse neutral: no decir "¡muy bien!" ni "¡exacto!".
- Anotar silencios, suspiros y dudas: suelen marcar dónde falla el diseño.
- Si después de **3 minutos** no logra la tarea, darla por no completada y pasar a la siguiente.

**Al terminar:** cuestionario (sección 6) y agradecer.

---

## 6. Qué medir

**Por cada tarea:**

| Medida | Cómo se anota |
|---|---|
| Éxito | 1 = la completó sola · 0 = no la completó o necesitó ayuda |
| Tiempo | Segundos, desde que termina la lectura hasta que completa la tarea |
| Errores | Cantidad de veces que fue a un lugar equivocado o apretó algo que no correspondía |
| Esfuerzo percibido | Al terminar la tarea, preguntar: "¿Te resultó Fácil, Medio o Difícil?" |
| Por dónde entró | Solo T1: menú "Préstamos" o Inicio "Juntas" |
| Cómo ingresó el juego | Solo T1 y T2: escaneó el QR, intentó escanear y terminó escribiendo, o escribió el código |

**Cuestionario final** (1 = totalmente en desacuerdo, 7 = totalmente de acuerdo):

| Afirmación | 1–7 |
|---|---|
| Estoy satisfecho con la facilidad para completar las tareas | |
| Estoy satisfecho con el tiempo que me tomó completarlas | |
| Estoy satisfecho con la información de la plataforma (mensajes, nombres, instrucciones) | |

**Preguntas abiertas:**
- ¿Qué es lo que más te gustó?
- ¿Qué crees que hay que mejorar?
- (Si ya prestaba antes) ¿Es más fácil o más difícil que como lo hacían antes? ¿Por qué?

---

## 7. Planilla de resultados

Todo se registra en **una sola planilla compartida en línea** (copia de `planilla-testing-admin.xlsx`),
que ambas sesiones llenan al mismo tiempo. Cada sesión escribe **solo en las filas de sus
participantes** (A: 1–3, B: 4–6) para no pisarse. Solo se llenan las celdas amarillas, y la mayoría
tiene listas desplegables.

| Hoja | Qué contiene |
|---|---|
| Participantes | Respuestas a las preguntas previas (sección 4) y la sesión (A/B) |
| Resultados | Una fila ya creada por cada participante y tarea (6 × 4) |
| Cuestionario | Cuestionario final (1 a 7) y preguntas abiertas, con promedios |
| Problemas | Un problema por fila, con su gravedad y la sesión que lo anotó |

**Gravedad de un problema:**
- **Grave:** no pudo completar la tarea.
- **Media:** la completó, pero con mucha duda, errores o demora.
- **Leve:** detalle de texto o apariencia que no impidió la tarea.

---

## 8. Análisis y conclusiones (completar después)

- ¿Qué tareas tuvieron menor éxito o más tiempo? ¿Por qué?
- ¿Qué problemas se repitieron en varios participantes (de ambas sesiones)?
- Lista final de mejoras, ordenada por gravedad y cantidad de participantes afectados.

---

## Anexo A — Hallazgos de la exploración previa

Problemas detectados al recorrer la app antes del testing. Entre paréntesis, la tarea que lo
confirma con usuarios reales (las "O" están en `tareas-opcionales.md`).

1. **Préstamos tiene dos nombres.** El menú dice "Préstamos" y el Inicio dice "Juntas", aunque
   llevan a la misma pantalla. Lo mismo, en menor grado, con "Miembros" / "Miembros del Club". (T1)
2. **La revisión de una copia no tiene botón propio.** Para dejar disponible una copia "Para
   revisar" hay que ir a Inventario, editarla y cambiar el estado a mano. Costó encontrarlo. (T3)
3. **El aviso "No se puede prestar" no dice cómo resolverlo.** Dice «Elige otra copia o escanea
   otro juego», pero no explica que se libera revisándola en Inventario, y en esa pantalla no hay
   dónde elegir copias. (O2)
4. **La devolución está escondida.** No hay botón "Devolver": solo aparece «Terminar préstamo y
   prestar otro juego» después de escribir el código de un juego prestado, y el texto sugiere que
   hay que prestar otro. (T2)
5. **"Miembros" es solo el staff,** pero el nombre (y la descripción "Nómina de miembros y staff
   del club") hace pensar que incluye a los estudiantes. (O11)

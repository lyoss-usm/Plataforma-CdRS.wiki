# Resultados

> **En corto:** probamos con 2 de 6 personas. No alcanza para medir, pero sí para encontrar
> problemas, y **todos los problemas son de interfaz**, no de la lógica del sistema. El equipo de UX
> pasa a prototipar las correcciones directo en el repo.
>
> Plan original de la prueba: [Propuesta Testing LabUX 25-11-26](https://github.com/lyoss-usm/Plataforma-CdRS/wiki/Propuesta-Testing-LabUX-25%E2%80%9011%E2%80%9026)
>
> Datos: [planilla](https://docs.google.com/spreadsheets/d/1rUaUrzyhIiUDqYNOG4ZAX0L6tgggu6X82RL0WPPN0ys/edit?usp=sharing)
>
> Versión probada: [v0.2.0](https://github.com/lyoss-usm/Plataforma-CdRS/releases/tag/v0.2.0)

---

## 1. Qué pasó

- No fue posible correr las dos sesiones (A y B) en paralelo: se testeó **de a una persona**.
- Cada sesión duró más de lo estimado; en ~1 hora entre preparación y prueba alcanzamos a
  **2 participantes** (sets 1 y 2).
- Con 2 personas los tiempos y puntajes son **solo referencia**: la prueba sirvió para encontrar
  errores, no para medir.
- Ambos participantes ya prestaban juegos con el sistema anterior (AppSheet).
- Falta revisar los videos para completar tiempos y comentarios.

## 2. Resultados por tarea

| Tarea | P1 | P2 | Lo observado |
|---|---|---|---|
| T1 · Prestar (celular) | ✅ | ✅ 93 s | P2 escaneó el QR sin problema. P1 intentó registrar a un estudiante que ya existía (error al entregarle los datos) y el mensaje «El registro ya existe.» no le dijo qué hacer. |
| T2 · Devolver (celular) | ✅ | ✅ 149 s | P2: «¿Desde dónde tengo que buscar?», «¿Me pide para no prestar otro juego?» |
| T3 · Dejar disponible (PC) | ✅ | ❌ | P2: «No encuentro dónde está», «Me perdí bastante». |
| T4 · Invitar al staff (PC) | ✅ 105 s | ✅ 132 s | P1 escribió mal el correo. P2 cerró la ventana de invitación sin querer y repitió. |

**Cuestionario (1 a 7):**

| | Facilidad | Tiempo | Información |
|---|---|---|---|
| P1 | 4 | 7 | 7 |
| P2 | 5 | 6 | 6,5 |

- **Lo que gustó:** el préstamo con QR («más rápido que escribir el nombre del juego») y la
  organización del inventario.
- **Qué mejorar:** a P1 le preocupa trabajar con RUT, porque hasta ahora registraban por nombre y
  puede haber problemas si el estudiante deja un documento sin RUT. P2 pidió botones más claros.
- **Comparado con el sistema anterior:** P1 lo encontró más fácil; P2, más difícil («el formulario era
  más simple»).

## 3. Problemas encontrados

Ordenados por gravedad. **Grave** = no pudo completar la tarea · **Media** = la completó con dudas o
errores · **Leve** = detalle que no la impidió.

| # | Problema | Dónde | Gravedad |
|---|---|---|---|
| 1 | No hay una acción para dejar disponible una copia «Para revisar»: hay que editarla en Inventario y cambiar el estado a mano. | Inventario | Grave |
| 2 | La devolución no tiene botón propio; el texto «Terminar préstamo y prestar otro juego» hace pensar que hay que prestar otro. | Préstamos | Media |
| 3 | La ventana de invitación se cierra sin aviso y se pierden los datos escritos. | Miembros | Media |
| 4 | Botones poco claros en general. | Todas | Media |
| 5 | Los mensajes de error no dicen qué hacer. Al registrar a un estudiante que ya existe, la app solo dice «El registro ya existe.», sin indicar qué dato se repite ni ofrecer usar el registro existente. | Préstamos | Leve |

Además se confirman dos hallazgos de la exploración previa
([Anexo A de la propuesta](https://github.com/lyoss-usm/Plataforma-CdRS/wiki/Propuesta-Testing-LabUX-25%E2%80%9011%E2%80%9026#anexo-a--hallazgos-de-la-exploración-previa)):
la devolución escondida (A.4) y la revisión sin botón propio (A.2).

**Pedidos del club** (no son errores; se discuten antes de implementarlos):

- Prestar buscando el juego **por nombre** («catan» → catan 1, catan 2…).
- Revisar la identificación del estudiante **solo por RUT**: antes registraban por nombre, y no está
  claro qué pasa si deja un documento sin RUT.
- Simplificar los ejemplares: casi ningún juego tiene más de una copia.
- Registrar piezas faltantes, asistencia a la junta y estadísticas de préstamos.

## 4. Conclusión

Ninguna tarea falló por la lógica del sistema (préstamos, permisos, base de datos). Fallaron por
**no encontrar dónde se hace cada cosa** o por **textos que confunden**. Como el sistema ya está
bastante avanzado, el foco del proyecto pasa a la **interfaz**, con rondas cortas de prueba y mejora.

El sábado 28-11 no se usó el sistema en producción: no alcanzamos a dejarlo listo. La fecha del uso
real queda por definir.

> **Recordar**: La interfaz tiene que ser mobile-first.

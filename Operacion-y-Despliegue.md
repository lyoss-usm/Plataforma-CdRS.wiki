# Operación y Despliegue

## Entornos

| Entorno | Para qué | Base de datos | Cuándo existe |
|---|---|---|---|
| Local | Desarrollo | Supabase local (`make start`) | Siempre |
| Preview UI | Revisar cambios de interfaz en una PR | Ninguna: modo mock (issue aparte) | Una por PR que lo pida |
| Preview DB (staging) | Revisar una PR que necesita la base | Proyecto Supabase de staging, **desechable y compartido** | Una PR a la vez |
| Producción | Uso del club | Supabase de producción | Siempre |

Proveedor cloud y plan de Supabase de producción: por decidir en #38.

## Previews por PR

**Decide una persona, no los archivos cambiados:** una PR puede necesitar la base sin tocar migraciones.

- El entorno se pide con un **comando** en la PR: `/revisar ui` (preview con mock) o `/revisar db`
  (slot con base). Sin comando no se despliega nada (documentación, dependencias, etc.).
- Las **etiquetas indican qué PR tiene entorno**; las pone y quita el workflow, no las personas:

  | Etiqueta | Significa | ¿Cuántas PRs? |
  |---|---|---|
  | `preview:ui` | Tiene una preview con mock activa | Varias a la vez |
  | `preview:db` | Tiene el slot con base (token único) | **Solo una** |

- Los archivos solo generan **avisos**: si la PR toca `supabase/migrations/` y se pidió `/revisar ui`,
  un comentario lo advierte. No bloquea.

### Slot único con base de datos

Un proyecto de Supabase **solo para staging**, separado de producción y desechable: sin datos reales,
se puede reiniciar o recrear cuando haga falta. Se asigna a la PR en revisión:

1. En la PR se comenta `/revisar db`.
2. Se reinicia la base (`supabase db reset`), se aplican las migraciones **de esa PR**, se carga el
   seed y se despliega la app apuntando a ella. La URL queda comentada en la PR.
3. La etiqueta `preview:db` pasa a esta PR. Si estaba en otra, se le quita y se le avisa ahí con un
   comentario: «el entorno pasó a #N».
4. `/liberar` o cerrar la PR reinicia el slot y quita la etiqueta.

Notas:

- Siempre `db reset` completo al cambiar de PR, nunca migraciones encima de otra PR.
- La lista de redirecciones de Auth necesita un comodín para las URLs de preview (si no, fallan login
  e invitaciones).
- Sus claves van solo en el GitHub Environment `preview-db`; nunca se mezclan con las de producción.
- Si el proyecto está en el plan gratis, se pausa por inactividad: el keep-alive (#48) o el propio
  `/revisar db` debe despertarlo.

### Comandos

Los atiende un workflow de GitHub Actions (`on: issue_comment`); no hace falta un bot externo.

| Comando | Hace |
|---|---|
| `/revisar ui` | Despliega la preview con mock y pone `preview:ui` |
| `/revisar db` | Toma el slot con base y mueve `preview:db` a esta PR |
| `/liberar` | Quita el entorno de esta PR y su etiqueta |

- Solo responde a `OWNER`, `MEMBER` o `COLLABORATOR` (`author_association`): el repo es público.
- Una etiqueta puesta a mano no despliega nada; la fuente de verdad es el workflow.
- Los secretos de preview viven en un GitHub Environment `preview-db`, separados de producción.

## CI y revisión

- **Los checks de calidad, seguridad y validación corren en todas las PRs.** Si son obligatorios, el
  workflow siempre arranca y cada job decide con `if:`; filtrar con `paths-ignore` deja la PR
  esperando un check que nunca corre.
- **Revisión con IA:** [CodeRabbit](https://www.coderabbit.ai/) (gratis y completo en repos públicos),
  configurado con `.coderabbit.yaml` (español, convenciones de `AGENTS.md`). Copilot code review es
  opcional para quien tenga Copilot Student. Complementa la revisión humana, no la reemplaza.
- **Dependencias:** Renovate o Dependabot; los patch se pueden mergear solos si el CI está en verde.

# Ejercicio 1 — Auditoría y endurecimiento del workflow de CI

> **Rama:** `tema-24/ejercicio-01` · **Tiempo:** 30 min · **Tipo:** En clase

## Objetivo

Auditar el `.github/workflows/ci.yml` plantado, priorizar los olores detectados y aplicar los 3 fixes más rentables, justificando cada decisión. Pinear las actions críticas a SHA específico y dejar un workflow endurecido en seguridad, reproducibilidad y feedback al desarrollador.

## Contexto

- Rama base: `tema-24/inicio`.
- Archivos relevantes: `.github/workflows/ci.yml` (objetivo del ejercicio), `.github/workflows/release.yml` (contexto adicional, no es objetivo principal), `package.json`.
- El `ci.yml` plantado contiene olores reales: actions sin pin a SHA (`@v3`), sin `cache:` en `setup-node`, un único job `ci` que mezcla `lint + typecheck + test`, sin bloque `permissions:`, sin `concurrency:` con `cancel-in-progress`, `runs-on: ubuntu-latest` (versión flotante), `on: push: branches: '*'` permisivo.
- Verificación con runner real es **opcional**: si tienes fork con GitHub Actions activado puedes pushear y ver el run. Si no, el ejercicio se entrega leyendo y editando los archivos.

## Pasos

1. **Setup.** Desde la raíz del repo:
   ```bash
   git checkout tema-24/ejercicio-01
   npm install
   npm test
   ```
   Las 7 suites deben pasar (incluida `ci-fixtures` que valida que el workflow sigue con los olores plantados).

2. **Diagnóstico.** Abre Claude y pide la auditoría inicial:
   ```
   Audita .github/workflows/ci.yml. Lista los problemas en una tabla con
   columnas: olor, riesgo (reproducibilidad / seguridad / coste / DX),
   severidad (alta/media/baja). Sin reescribir todavía.
   ```
   Copia la tabla resultante a `CI-AUDIT.md`.

3. **Priorización.** Pide los 3 fixes que más rentan:
   ```
   De los problemas detectados, dame los 3 que más rentan arreglar primero
   y por qué. Considera impacto en seguridad, tiempo de pipeline y
   feedback al desarrollador.
   ```
   Documenta la priorización en `CI-AUDIT.md`.

4. **Aplicación de fixes.** Aplica los 3 fixes **uno a uno**, viendo el diff antes de aceptar. Para cada uno:
   ```
   Aplica el fix N. Muéstrame el diff. Explica qué cambia en el feedback del PR.
   ```
   Captura el diff y la explicación en `CI-AUDIT.md`.

   Como mínimo aplica:
   - Separar `lint / typecheck / test` en jobs con `needs:`.
   - Añadir `permissions: contents: read` al workflow.
   - Añadir `concurrency:` con `cancel-in-progress: true`.

5. **Pin a SHA.** Pinea `actions/checkout` y `actions/setup-node` a SHA específico:
   ```
   Resuelve cada uses: actions/X@vY a su SHA inmutable y deja el tag
   como comentario al lado. Muéstrame el diff completo.
   ```

6. **Sección "Qué dejo para otra iteración".** En `CI-AUDIT.md`, escribe al menos 2 puntos sobre olores que **no** has tocado en este ejercicio y por qué (típicos: job de scan, matrix de Node, runner pinneado a `ubuntu-22.04`). Justifica cada uno.

7. **(Opcional) Verificación con runner real.** Si tienes fork con GitHub Actions:
   ```bash
   git push <tu-fork> tema-24/ejercicio-01:tu-rama
   # Abre el fork en GitHub Actions, observa el run. El primer run con
   # cache: 'npm' tarda más; el segundo se beneficia.
   ```
   Anota en `CI-AUDIT.md` cualquier observación relevante.

## Criterio de éxito

- [ ] `CI-AUDIT.md` existe con: tabla de olores (mínimo 5), 3 fixes priorizados con justificación, 3 diffs aplicados con explicación, sección "Qué dejo para otra iteración" con mínimo 2 puntos justificados.
- [ ] El `ci.yml` final tiene `permissions:` declaradas (mínimo `contents: read`), `concurrency:` con `cancel-in-progress: true`, jobs separados con `needs:` para `lint / typecheck / test`, actions principales pinneadas a SHA con comentario del tag.
- [ ] `npm test` sigue verde. **Nota:** el smoke test `ci-fixtures` quedará en rojo porque valida que el workflow sigue con los olores plantados — es esperable y forma parte del ejercicio. Documéntalo en el `.md`.

## Preguntas de reflexión

1. ¿Qué fix de los 3 te ahorra más tiempo en el día a día? ¿Cuál te ahorra más en una incidencia de seguridad?
2. Si tu equipo tuviera que adoptar **una sola** regla de revisión de workflows, ¿cuál pondrías y por qué?
3. ¿En qué punto del ciclo (commit hook, CI, code review humano, política de plataforma) detectarías estos olores en tu equipo? Justifica.

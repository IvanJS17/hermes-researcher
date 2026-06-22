---
name: codex-workflow
description: Reglas固定的 para usar Codex CLI en este entorno. Cuando Iván pida código, siempre usar Codex.
version: 1.0.0
author: Nyx
---

# Codex Workflow — Reglas de Uso

## Regla absoluta

**Para TODA tarea de código:** usar `codex --yolo exec` — siempre.

**Para planear:** usar MiniMax (modelo actual) u otro modelo que Iván indique.

## Cuándo Memory vs Skills (lección aprendida)

**Memory** → hechos concisos (límite 2,200 chars). Solo datos breves, no procedimientos.

**Skills** → flujos de trabajo detallados, sin límite. Cargadas on-demand cuando se necesitan.

**Cuando la memoria está llena:**
1. NO borrar entradas arbitrariamente
2. Convertir la información redundante en skill
3. En memoria dejar solo un apuntador corto a la skill
4. Si necesitas agregar algo nuevo a memoria Y ya está llena, consolidar entradas relacionadas primero

**Esta lección vino de:** borrar la entrada de RALISER cuando no cupo, en vez de crear una skill con ella.

## Por qué --yolo

El sandbox de Codex usa bubblewrap/user namespaces, que está bloqueado en este entorno. Sin `--yolo`, los comandos fallan con:

```
bwrap: loopback: Failed RTM_NEWADDR
```

## Uso básico

```bash
# Una tarea (desde cualquier dir)
codex --yolo exec -C /path/al/proyecto "tarea a ejecutar"

# Background para tareas largas
codex --yolo exec -C /path/al/proyecto "tarea" &
```

## Invocación correcta desde Hermes

⚠️ `delegate_task` con `acp_command="codex"` NO funciona para exec en este entorno — Codex rechaza `--acp --stdio` como argumentos.

**Manera correcta: llamada directa a terminal() con pty=true:**
```python
terminal(
    command="codex --yolo exec -C /home/ivan/.hermes/projects/facturama-portal 'Fix the download bug'",
    background=True,   # para tareas largas
    pty=True,
    notify_on_complete=True,
    watch_patterns=["ERROR", "Traceback", "done", "Committed"]
)
```

Para monitorizar: `process(action="poll", session_id="...")` o `process(action="log", session_id="...")`.

Para enviar input si Codex pregunta: `process(action="submit", session_id="...", data="respuesta")`.

Para matar: `process(action="kill", session_id="...")`.

## Despliegue de sub-agentes para testing

Cuando Iván pide ejecutar pruebas, se pueden lanzar múltiples Codex en paralelo si las áreas de test son disjuntas (no tocan los mismos archivos):

```python
# 3 agentes para 3 archivos de test distintos
terminal(command="codex --yolo exec -C ~/.hermes/projects/facturama-portal 'Write tests for invoice series...'",
         background=True, pty=True, notify_on_complete=True)
terminal(command="codex --yolo exec -C ~/.hermes/projects/facturama-portal 'Write tests for dashboard...'",
         background=True, pty=True, notify_on_complete=True)
terminal(command="codex --yolo exec -C ~/.hermes/projects/facturama-portal 'Write tests for CFDI detail...'",
         background=True, pty=True, notify_on_complete=True)
```

**Requisitos para paralelismo seguro:**
- Archivos de salida disjuntos (`test_invoice_series.py`, `test_dashboard.py`, `test_cfdi_detail.py`)
- Ningún agente modifica archivos existentes (solo crea nuevos)
- Cada agente tiene su propio prompt independiente sin dependencias entre sí

Después de que terminen: correr suite completo con `pytest tests/ -v` para verificar que todo integra bien.

## Después de código

1. Verificar que el código compila/funciona
2. Para cambios de backend/rutas/modelos con Codex, lanzar una revisión independiente antes de pasar a la siguiente fase: pedir a otro Codex que compare el commit contra el alcance, busque regresiones 500/4xx, validaciones no capturadas, errores de schema/migración, atomicidad de escrituras dependientes/asociaciones y overreach. Si encuentra issues, corregirlos con TDD en un commit separado antes de continuar.
3. En features de formularios/rutas que guardan una entidad y relaciones asociadas (ej. cliente + productos), exigir que Codex revise atomicidad: validar relaciones antes de guardar la entidad o usar una transacción única. Agregar tests de rechazo que comprueben que un error no crea ni muta la entidad principal y que no cambia asociaciones existentes.
3. En features con archivos sensibles o datos derivados (ej. CSD): pedir que la revisión verifique privacidad de datos, límites de tamaño, errores upstream controlados, semántica de “último activo” en queries, fechas inválidas y cobertura de tests. El patrón detallado para facturama-portal está en `references/facturama-portal-phase-review.md` y `facturama/references/csd-management-dashboard-alerts.md`.
4. En features Flask con templates compartidos o blueprints opcionales, pedir que la revisión verifique compatibilidad de `url_for`: tests/app factories a veces registran solo un subconjunto de blueprints. Ver referencia: `references/facturama-portal-phase-review.md`.
5. Correr suite completa después de la corrección y confirmar el conteo de tests.
5. Reportar a Iván qué cambió, commits y tests.
6. Si la tarea fue compleja, ofrecer crear una skill

## Pitfall: mega-prompts con código hacen que Codex falle

⚠️ **NO pasar bloques de código SQL, Jinja, Python o HTML directamente dentro del prompt de Codex.** Codex interpreta fragmentos de código como comandos shell y produce errores como:

```
bash: src/templates/dashboard.html: Permission denied
cfdi.folio: command not found
```

**Lección de la sesión 2026-04-30:** un prompt de ~200 líneas con SQL DDL embebido + templates Jinja + código Python falló estrepitosamente (Codex terminó en un REPL de Python sin avanzar). El mismo trabajo dividido en 3 prompts de ~30 líneas cada uno (sin código inline, solo descripciones procedurales) funcionó perfectamente.

**Regla:** describir QUÉ hacer, no COPIAR el código a escribir. Decir "Add invoice_series table with columns: issuer_id, series, next_folio, active" en vez de pegar el `CREATE TABLE` completo.

## Pitfall: ampersands y heredocs en comandos de terminal

⚠️ **Al usar `python3 << 'PYEOF'` (heredoc), el shell NO interpreta variables pero el comando completo sigue pasando por el parser de Hermes.** Si el código contiene `&` (ampersand), Hermes lo interpreta como backgrounding y rechaza el comando:

```
Foreground command uses '&' backgrounding. Use terminal(background=true)...
```

**Solución:** escribir el script en un archivo `.py` (con `write_file`) y luego ejecutarlo con `python3 scripts/nombre.py`. Esto evita ambos problemas: el ampersand en heredocs y los bloques largos de código en los prompts de Codex.

## Pre-lanzamiento: clarificar antes de disparar agentes

Cuando Iván pide una feature grande con ambigüedades, **SIEMPRE hacer preguntas de clarificación antes de lanzar agentes**. Un prompt preciso ahorra iteraciones. Preguntar sobre:

- Criterios específicos de la feature (qué sí, qué no)
- Cómo se entrega el resultado (descarga, email, pantalla)
- Quién accede (admin vs usuario final)
- Preferencias técnicas (librerías, formatos)
- Automatización vs manual

Ejemplo real (reportes): 6 preguntas aclararon PDF descargable, sin envío automático, solo admin, gráficas sí, comparativos sí, por tipo CFDI no.

## Contrato de datos para agentes paralelos

Cuando 2+ agentes Codex trabajan en paralelo sobre una misma feature (backend vs frontend), definir un **contrato de datos JSON explícito** en ambos prompts para que los agentes no dependan de adivinar la interfaz:

```json
{
  "issuer": {...},
  "summary": {...},
  "cfdis": [...],
  "by_product": [...],
  "by_client": [...],
  "monthly_trend": [...]
}
```

El contrato va copiado textualmente en ambos prompts, en una sección `DATA CONTRACT`. Así el backend sabe qué endpoints exponer y el frontend sabe qué estructura consumir.

## División de tareas grandes

Cuando Iván pide múltiples features en un solo mensaje:

1. **Analizar** el código primero (leer archivos relevantes con `read_file`)
2. **Clarificar** ambigüedades con Iván antes de disparar agentes
3. **Dividir** en sub-tareas independientes (una por commit lógico)
4. **Crear una rama feature** cuando el trabajo será revisado antes de merge/deploy
5. **Lanzar Codex secuencialmente (no en paralelo)** cuando las tareas tocan los mismos archivos, para evitar conflictos de merge
6. **Lanzar en paralelo** solo cuando las tareas tocan archivos disjuntos — definir contrato de datos si comparten API
7. **Exponer revisión local primero**: levantar/usar el portal local desde la rama feature para que Iván revise
8. **No mergear ni desplegar producción** hasta que Iván dé aprobación explícita; después hacer merge a main, push, pull en VPS/restart y verificación

Ejemplo de la sesión facturama-portal:
- F1 (series/folios): models, routes, templates → lanzado primero
- F2 (dashboard) + F3 (products): templates distintos a F1 → lanzados en paralelo después de F1
- Reportes (backend + frontend): lanzados en paralelo con contrato JSON compartido en prompts

### Patrón: swarm por fases con rama de revisión

Para cambios grandes en apps de Iván donde producción existe:

1. Baseline: `git status --short`, rama actual, suite de tests.
2. Crear `feature/<nombre-descriptivo>` antes de tocar código.
3. Primer agente para fundamentos compartidos (schema/helpers/API contracts) — normalmente secuencial.
4. Agentes paralelos solo para tareas disjuntas (tests separados, templates independientes, revisiones), no para rutas/modelos compartidos.
5. Cada agente debe correr tests y hacer commit lógico en la rama feature.
6. Integrar, correr suite completa y levantar portal local para revisión de Iván.
7. Para QA local: hacer `git push -u origin HEAD` de la rama feature (respaldo/PR), reiniciar el Flask local desde esa misma rama, verificar `/health`, y reportar URL + branch + último commit. No tocar producción.
8. Con OK explícito: merge a main, push, pull/restart en VPS, smoke test.

Este patrón evita que el usuario piense que la rama feature ya implica producción: producción es un paso separado y gated por aprobación.

### Checklist de QA local para facturama-portal

Cuando Iván aprueba pasar a QA visual local después de fases completas:

1. Confirmar rama y tracking: `git status -sb`, `git log --oneline -5`.
2. Pushear solo la rama feature: `git push -u origin HEAD`.
3. Si puerto 5000 ya está en uso, identificar que sea el Flask local del repo antes de matarlo: `lsof -iTCP:5000 -sTCP:LISTEN -Pn`, `readlink -f /proc/<pid>/cwd`.
4. Reiniciar localmente desde el repo/rama actual: `python3 -m flask run --host=0.0.0.0 --port=5000`.
5. Verificar salud: `curl -sS -i http://127.0.0.1:5000/health`.
6. Reportar a Iván: rama, último commit, URL local, health check y lista de áreas a revisar.
7. Repetir explícitamente que NO se hizo merge/deploy/VPS restart.
## Pitfall: agentes paralelos que tocan el mismo archivo pueden solaparse sin conflicto (pero revisar)

En un swarm de 3 agentes (login, logo, regímenes), dos agentes modificaron `base.html` en commits separados:
- Auth agent: agregó `{% if session.get("is_authenticated") %}` + link de logout
- Logo agent: reemplazó `<span>🏢</span><span>Facturama Portal</span>` por `<img>`

Git aplicó ambos cambios limpiamente porque tocaban líneas distintas. El logo agent además heredó los cambios del auth agent porque leyó el archivo después del commit de auth.

**Regla:** si dos agentes DEBEN tocar el mismo archivo, lanzarlos secuencialmente (el segundo espera al commit del primero). Si se lanzan en paralelo, revisar el diff final manualmente — git puede mergear limpiamente si tocan regiones distintas, pero la integración visual/HTML puede necesitar ajustes.

⚠️ **Los prompts que contienen `url_for(...)` o caracteres como `'`, `(`, `)` rompen el shell.** El agente falla con `syntax error near unexpected token`)` sin que sea obvio por qué.

**Error típico:** intentar escapar comillas simples dentro de comillas simples (`'\''`) en un prompt lanzado con `terminal(command='...')`. El parser de shell se confunde con los paréntesis del `url_for`.

**Solución:** usar comillas **dobles** `"..."` para todo el prompt de Codex. Esto evita tener que escapar comillas simples. También eliminar cualquier secuencia `'\''` y simplificar las referencias a `url_for`: en vez de copiar la sintaxis exacta, decir "use url_for with endpoint reports.selector".

**Ejemplo que falla:**
```bash
terminal(command='codex --yolo exec ... "url_for('\''reports.selector'\'')"')  # ❌
```

**Ejemplo que funciona:**
```bash
terminal(command="codex --yolo exec ... \"Add link using url_for with reports.report_selector\"")  # ✓
```

## Pitfall: agentes paralelos y directorios nuevos

⚠️ Cuando un agente Codex necesita crear archivos en un directorio nuevo (ej. `src/static/img/`), el agente puede fallar si el directorio no existe. Codex no siempre crea directorios intermedios automáticamente.

**Síntoma:** `cp: cannot create regular file '...': No such file or directory`

**Solución:** antes de lanzar agentes paralelos, pre-crear todos los directorios necesarios:
```bash
mkdir -p src/static/img/
```

También aplica a `downloads/`, `backups/`, o cualquier ruta nueva que los agentes vayan a usar.

## Checklist de integración post-agentes paralelos

Cuando 2+ agentes Codex trabajaron en paralelo y ambos terminaron, SIEMPRE ejecutar esta checklist antes de declarar victoria:

Referencia adicional para revisiones por fase en Flask/facturama-portal: `references/facturama-portal-phase-review.md`.


1. **Nombres de templates** — ¿El backend renderiza `index.html` pero el frontend creó `selector.html`? Unificar a uno solo y eliminar el otro.
2. **Nombres de campos** — ¿El backend devuelve `product_name` pero el template espera `producto`/`name`? Verificar cada campo: `count` vs `cfdis`/`cantidad`, `created_at` vs `date`/`fecha`.
3. **Placement de rutas** — ¿El `@bp.get` vs `@api_bp.get` coincide con lo que los templates llaman en `url_for`?
4. **Paso de variables** — ¿La ruta pasa `report=payload` (anidado) pero el template espera `issuer`/`summary`/`cfdis` (plano)? Si el template usa `{{ issuer.legal_name }}`, la ruta debe pasar `issuer=payload["issuer"]`, no `report=payload`.
5. **Tests** — Si se modificó `base.html`, correr `pytest tests/ -v`. Cualquier `url_for` a un blueprint que los tests no registran romperá todos los tests que extienden base.html. Si pasa, cambiar a URL directa (`href="/reports"`).
6. **Reinicio de servidor** — Flask en modo debug NO siempre recarga templates. Si los cambios no se reflejan, matar y relanzar el proceso.

**Lección de la sesión 2026-05-11:** backend y frontend de reportes divergieron en 5 de los 6 puntos checklist. El pipeline funcionó tras ~15 correcciones de integración. El contrato de datos JSON en los prompts redujo pero NO eliminó el drift — los agentes aún toman decisiones locales sobre nombres de archivos, campos y rutas.

## Pitfall: pre-crear archivos/directorios que el agente necesita\n\n⚠️ **Si un agente Codex debe trabajar con un archivo que NO está en git (logo, assets, datos externos), copiarlo al directorio de trabajo ANTES de lanzar el agente.** El agente no puede crear directorios ni copiar archivos desde fuera del repo. Si no encuentra el archivo, falla.\n\n**Ejemplo real (logo):** el agente necesitaba `src/static/img/logo.png` pero el directorio `src/static/img/` no existía. Falló con `No such file or directory`. Solución:\n\n```bash\nmkdir -p src/static/img\ncp /ruta/externa/logo.png src/static/img/logo.png\n# Ahora sí lanzar el agente\n```\n\n**Regla:** antes de lanzar un agente que opera sobre archivos externos, hacer `ls -la <path>` para verificar que existen.\n\n## Pitfall: Flask debug no recarga templates

⚠️ **Flask en modo `debug=True` recarga cambios en archivos `.py`, pero NO siempre detecta cambios en templates `.html`.** Si editaste un template y los cambios no se ven en el navegador, el servidor está sirviendo la versión en caché.

**Solución:** matar el proceso y relanzar:
```bash
kill $(lsof -ti:5000) 2>/dev/null; sleep 1
cd ~/.hermes/projects/facturama-portal && python3 -m flask run --host=0.0.0.0 --port=5000 &
```

Verificar con `curl -s http://localhost:5000/health` que arrancó antes de volver a probar.

## Prompt efectivo para Codex

Un buen prompt de Codex debe:
- Tener ≤50 líneas (ideal ≤30)
- Describir el QUÉ, no el CÓMO (Codex lee el código existente y decide la implementación)
- Usar bullets numerados o checkboxes para pasos secuenciales
- Incluir los archivos a modificar al final como referencia
- Terminar con: "Commit as: feat: <mensaje>"
- NO incluir bloques de código inline (SQL, Python, Jinja, etc.)

## Ejemplos de tareas

- "Add a login form to the homepage"
- "Fix the bug in the CFDI creation flow"
- "Refactor the database queries to use parameterized SQL"
- "Write tests for the invoice model"

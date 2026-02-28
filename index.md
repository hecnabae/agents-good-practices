# Buenas prácticas para usar agentes al programar (tipo Codex)

Sí, los agentes programan. También se inventan cosas si les dejas. Aquí van prácticas que evitan el caos.

---

## 1) Instrucciones persistentes con `AGENTS.md` (para no repetirlo todo)
- Crea un `AGENTS.md` en la **raíz** con reglas globales.
- Añade `AGENTS.md` por **carpeta** (`/backend`, `/frontend`, `/infra`) si hay normas específicas.
- Qué debe incluir:
  - Comandos exactos: **build/test/lint**
  - Convenciones: arquitectura, naming, formato, estructura
  - Definición de **“Done”** (qué valida que está correcto)
  - Reglas de seguridad: secretos, PII, auth, etc.

> Idea: el agente trabaja mejor si le das carriles. Si no, improvisa.

---

## 2) Prompts con estructura: Contexto + Objetivo + Verificación
Usa siempre este patrón:
- **Objetivo**: qué quieres y qué NO quieres
- **Contexto**: archivos relevantes (rutas)
- **Restricciones**: librerías permitidas, compatibilidad, estilo
- **Criterios de aceptación**: outputs esperados, comportamiento
- **Verificación**: comandos que debe ejecutar y pasar

Ejemplo:
- “Implementa X en `src/...` siguiendo el patrón de `FooService`”
- “No cambies dependencias”
- “Debe pasar `mvn test` y `npm run lint`”

---

## 3) Evita el “prompt spaghetti” con documentos de control
Para tareas medianas/grandes:
- `PLAN.md` (o `PLANS.md`): pasos, decisiones, riesgos
- `IMPLEMENTATION.md`: ejecución, checklist, comandos
- `ACCEPTANCE.md`: criterios de aceptación claros

Beneficio: menos deriva, menos “refactor total porque sí”.

---

## 4) Bucle obligatorio: plan → cambio mínimo → test → fix
Hazlo “procedimental”:
1. Plan breve (5-10 líneas)
2. Cambios mínimos y justificados
3. Ejecuta tests/lint/build
4. Si falla, arregla y repite

Regla de oro: **si no verifica, no confíes**.

---

## 5) PRs pequeños: reduce el radio de destrucción
Divide el trabajo:
- Infra/config por un lado
- Lógica por otro
- UI por otro
- Docs/tests por otro

Si el diff parece una novela: mala señal.

---

## 6) Usa “Skills” para tareas repetibles
Crea “skills” para recetas recurrentes:
- “crear endpoint Spring”
- “actualizar DTO + mapper + tests”
- “generar migración SQL”
- “añadir pantalla Angular con patrón del proyecto”

Así no metes 200 líneas de instrucciones en cada prompt.

---

## 7) Especificación primero cuando importa (SDD)
Para cambios con impacto:
- Define alcance
- Casos normales + edge cases
- Contrato (API, DTOs, eventos)
- Criterios de aceptación
- Plan de tests

Menos “vibe coding”, más producción que no arde.

---

## 8) Seguridad y control de daños (“blast radius”)
Declara reglas explícitas:
- No ejecutar comandos destructivos (rm, drop, migraciones irreversibles) sin confirmación
- No tocar secretos
- No loggear PII
- No cambiar dependencias sin justificar

---

## 9) Contexto real: referencia archivos, no lo expliques todo con texto
En vez de describir el sistema:
- Señala rutas y archivos
- “Sigue este patrón”
- “Reutiliza X, no dupliques”
- “No toques Y”

Eso reduce inventos.

---

## 10) Estandariza en equipo: checklist y definición de “done”
Incluye en el repo:
- Checklist de PR
- Reglas de tests mínimos
- Convenciones de severidad (P0/P1…)
- Qué se considera bug vs nit

El agente, como la gente, mejora con límites.

---

## Mini plantilla de `AGENTS.md` (simple y efectiva)

- **Backend**
  - Test: `mvn -q test`
  - Build: `mvn -q package`
- **Frontend**
  - Lint: `npm run lint`
  - Test: `npm test`
- **Reglas**
  - No cambies dependencias sin motivo + nota en PR
  - Siempre añade/actualiza tests si cambias lógica
  - No loggear datos sensibles
- **Done**
  - Tests + lint OK
  - Documentación mínima (OpenAPI/README) actualizada si aplica

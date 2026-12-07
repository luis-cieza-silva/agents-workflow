# agents-workflow

[Read in English](README.md)

Una skill que escribe el `AGENTS.md` o el `CLAUDE.md` de tu proyecto con **tu forma de
trabajar**: si se planifica antes de programar, qué va en rama, cómo se abren los pull
requests, qué se revisa antes de integrar y dónde quedan las decisiones.

`/init` lee tu código y describe el proyecto. Esta skill agrega lo que el código no dice: tus
reglas de trabajo. Primero revisa el repositorio y solo pregunta lo que no puede deducir.

## Qué hace

1. Revisa el repositorio: stack, scripts, CI, despliegue e historial de commits.
2. Te muestra en cinco líneas lo que dedujo, para que lo corrijas.
3. Te pregunta por bloques, con la opción recomendada primero: contexto, planificación, ramas
   y pull requests, issues, verificación, CI/CD, documentación y seguridad. Siempre puedes
   responder «decide tú».
4. Te muestra el borrador y solo escribe el archivo cuando lo apruebas.

Escribe `AGENTS.md`, el archivo que lee la mayoría de los agentes, o `CLAUDE.md` si solo usas
Claude Code. Si usas los dos, el `CLAUDE.md` solo importa el `AGENTS.md`, así las reglas
viven en un solo lugar. Te habla en tu idioma y escribe el archivo en el idioma que elijas.

En [examples/AGENTS.md](examples/AGENTS.md) hay un ejemplo de cómo queda el archivo.

## Instalación

**Claude Code**, como plugin:

```
/plugin marketplace add luis-cieza-silva/agents-workflow
/plugin install agents-workflow@agents-workflow
```

**Otros agentes** (Codex, Cursor, Gemini CLI, GitHub Copilot y otros que aceptan skills):

```
npx skills add luis-cieza-silva/agents-workflow
```

**A mano:** copia [`skills/agents-workflow/`](skills/agents-workflow) en la carpeta de skills
de tu agente; por ejemplo, `~/.claude/skills/agents-workflow/` para todos tus proyectos, o
`.claude/skills/agents-workflow/` dentro de un repositorio.

## Uso

En tu proyecto, pídele a tu agente: «crea el AGENTS.md de este proyecto» (o «el CLAUDE.md»).
Se usa una vez por proyecto. Después, cuando una regla cambie, se cambia en el archivo en ese
momento.

## Licencia

[MIT](LICENSE)

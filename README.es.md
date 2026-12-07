# agents-workflow

[Read in English](README.md)

Una skill para agentes de código (Claude Code, Codex, OpenCode, Antigravity y otros) que
escribe el `AGENTS.md` de tu proyecto con **tu forma de trabajar**: si se planifica antes de
programar, qué va en rama, cómo se abren los pull requests, qué se revisa antes de integrar y
dónde quedan las decisiones.

El `/init` de los agentes lee tu código y describe el proyecto. Esta skill agrega lo que el
código no dice: tus reglas de trabajo. Primero revisa el repositorio y solo pregunta lo que no
puede deducir.

## Qué hace

1. Revisa el repositorio: stack, scripts, CI, despliegue e historial de commits.
2. Te muestra en cinco líneas lo que dedujo, para que lo corrijas.
3. Te pregunta por bloques, con la opción recomendada primero: contexto, planificación, ramas
   y pull requests, issues, verificación, CI/CD, documentación y seguridad. Siempre puedes
   responder «decide tú».
4. Te muestra el borrador y solo escribe el archivo cuando lo apruebas.

`AGENTS.md` es un formato abierto que lee la mayoría de los agentes de código, así que un solo
archivo sirve para todos los que uses. Para los agentes que leen su propio archivo, agrega una
línea que remite al `AGENTS.md` (en Claude Code, un `CLAUDE.md` con `@AGENTS.md`), así las
reglas viven en un solo lugar. Si ya tienes un `CLAUDE.md` u otro archivo de reglas, parte de
él. Te habla en tu idioma y escribe el archivo en el idioma que elijas.

En [examples/AGENTS.md](examples/AGENTS.md) hay un ejemplo de cómo queda el archivo.

## Instalación

**Claude Code**, como plugin:

```
/plugin marketplace add luis-cieza-silva/agents-workflow
/plugin install agents-workflow@agents-workflow
```

**Codex, OpenCode, Antigravity, Cursor y otros agentes**, con [skills](https://skills.sh):

```
npx skills add luis-cieza-silva/agents-workflow
```

Se instala en `.agents/skills/`, la carpeta que comparten esos agentes, y detecta los agentes
que tienes. Agrega `-g` para instalarla en todos tus proyectos, o `-a codex` para elegir un
agente.

**A mano:** copia [`skills/agents-workflow/`](skills/agents-workflow) en la carpeta de skills
de tu agente: `.agents/skills/` para la mayoría, `.claude/skills/` para Claude Code, dentro
de un repositorio o en tu carpeta personal para todos tus proyectos.

## Uso

En tu proyecto, pídele a tu agente: «crea el AGENTS.md de este proyecto».
Se usa una vez por proyecto. Después, cuando una regla cambie, se cambia en el archivo en ese
momento.

## Licencia

[MIT](LICENSE)

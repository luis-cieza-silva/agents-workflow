<div align="center">

# agents-workflow

**Tu agente planifica contigo, te pregunta antes de programar y trabaja como tú decides.**

Una skill que escribe el `AGENTS.md` de tu proyecto preguntándote cómo quieres trabajar.

[![Licencia: MIT](https://img.shields.io/badge/licencia-MIT-FF7A1A.svg)](LICENSE)
[![AGENTS.md](https://img.shields.io/badge/escribe-AGENTS.md-0E1014.svg)](https://agents.md)
[![Funciona con](https://img.shields.io/badge/funciona_con-Claude_Code_·_Codex_·_OpenCode_·_Antigravity-A9AFBB.svg)](#instalación)

[Instalación](#instalación) · [El flujo](#el-flujo-de-trabajo-que-propone) · [Cómo funciona](#cómo-funciona) · [Ejemplo](examples/AGENTS.md) · [Read in English](README.md)

</div>

---

El `/init` de los agentes lee tu código y describe el proyecto. Lo que no puede saber es
**cómo quieres trabajar**: si se planifica antes de programar, qué va en rama, cuándo un pull
request está listo, qué se revisa antes de integrar o dónde quedan las decisiones. Esta skill
te lo pregunta y lo deja escrito una sola vez, para que no tengas que repetirlo en cada
sesión.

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
que tienes. Agrega `-g` para todos tus proyectos, o `-a codex` para elegir un agente.

<details>
<summary><b>A mano</b></summary>

Copia [`skills/agents-workflow/`](skills/agents-workflow) en la carpeta de skills de tu
agente: `.agents/skills/` para la mayoría, `.claude/skills/` para Claude Code, dentro de un
repositorio o en tu carpeta personal para todos tus proyectos.

</details>

Después, en tu proyecto, pídele a tu agente:

> crea el AGENTS.md de este proyecto

## El flujo de trabajo que propone

La entrevista recomienda este ciclo. Cada paso es una pregunta, así que te quedas con lo que
le sirve a tu proyecto y cambias el resto.

```mermaid
flowchart TD
    S[git fetch al iniciar la sesión] --> P[Planificar y discutir]
    P -- Sin acuerdo --> P
    P -- De acuerdo --> I[El plan pasa a issues]
    I --> C{Tipo de cambio}
    C -- Documentación o arreglo mínimo --> M[Directo a main]
    C -- Lo demás --> R[Rama]
    R --> F[git fetch antes del push y del PR]
    F --> D[Pull request en borrador]
    D --> T[Pruebas en local]
    T -- Hay observaciones --> R
    T -- Aprobado --> L[Listo para integrar]
    L --> CI[CI]
    CI -- Falla --> R
    CI -- Pasa --> G[Integrar en main]
    G --> CD[Despliegue automático]

    classDef you fill:#FF7A1A,stroke:#FF7A1A,color:#15171C
    classDef agent fill:#161920,stroke:#A9AFBB,color:#ECEEF2
    class P,C,T,L you
    class S,I,M,R,F,D,CI,G,CD agent
    linkStyle default stroke:#A9AFBB
    linkStyle 1,9,12 stroke:#FF4B3B,color:#FF4B3B
```

<sub>Naranja: decides tú. Gris: lo hacen el agente y el CI. Rojo: lo que falla vuelve atrás.</sub>

## Cómo funciona

| Paso | Qué hace el agente |
|---|---|
| **1. Revisa** | El repositorio: stack, scripts, CI, despliegue, historial de commits, quién puede leer el repositorio y cualquier archivo de reglas que ya tengas (`CLAUDE.md`, `GEMINI.md`…). |
| **2. Confirma** | Te muestra en cinco líneas lo que dedujo, para que lo corrijas. No te lo vuelve a preguntar. |
| **3. Pregunta** | Un bloque por vez, cuatro preguntas como máximo, con la recomendada primero: el objetivo en una línea corta, planificación y cómo no construir de más, ramas y pull requests, issues, verificación, CI/CD, documentación, seguridad y qué archivos se versionan. Siempre puedes responder «decide tú». |
| **4. Escribe** | Te muestra el borrador y solo escribe el `AGENTS.md` cuando lo apruebas. Menos de 150 líneas, una regla por viñeta, con tus palabras. |

Te habla en tu idioma y escribe el archivo en el idioma que elijas.

## Un solo archivo para todos los agentes

`AGENTS.md` es un [formato abierto](https://agents.md) que lee la mayoría de los agentes de
código, así que las reglas viven en un solo lugar. Para los agentes que leen su propio
archivo, la skill agrega una línea que remite al `AGENTS.md`, nunca una copia, porque las
copias se desactualizan:

| Agente | Lee |
|---|---|
| Codex, OpenCode, Cursor, Antigravity y otros | `AGENTS.md` |
| Claude Code | `CLAUDE.md` con `@AGENTS.md` |

Si ya tienes un `CLAUDE.md` u otro archivo de reglas, sus reglas pasan al `AGENTS.md`.

## Versionado o no

Estos archivos guardan tus decisiones y a veces datos personales. Tú decides, archivo por
archivo, cuáles van a git. Incluso un repositorio privado puede compartirse con compañeros o
entregarse a un cliente con todo su historial, así que la skill recomienda mantener en local lo
que no quieras que lea otra persona, y versionar solo lo que sea seguro para todos los que tienen
o puedan llegar a tener acceso. Si algo se versionó
por error, te propone cómo arreglarlo, y nunca borra un repositorio ni reescribe el historial
sin tu confirmación.

## Qué ganas

- **Un objetivo claro:** una línea corta que tú apruebas, para que el agente no se desvíe, y un
  resultado que revisar al cerrar cada etapa.
- **Menos retrabajo:** las dudas se resuelven antes de programar, no después.
- **El contexto no se pierde:** cada pendiente queda en un issue, no en un mensaje del chat.
- **Sabes por qué se hizo cada cosa:** las decisiones se escriben al tomarlas.
- **No repites las reglas:** se cargan en cada sesión.
- **Pull requests chicos y fáciles de revertir**, y menos minutos de CI gastados en borradores
  y documentación.
- **La decisión sigue siendo tuya:** el agente propone y escribe, tú apruebas.

En [examples/AGENTS.md](examples/AGENTS.md) hay un ejemplo de cómo queda el archivo.

## Licencia

[MIT](LICENSE) © Luis Cieza

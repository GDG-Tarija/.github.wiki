# 📚 Guía de trabajo del equipo — GDG Tarija

Esta es la página central de los lineamientos para trabajar en los proyectos de la org **GDG-Tarija**.

Son proyectos de comunidad: la idea es tener un orden mínimo que todos puedan seguir sin fricción, no un proceso rígido.

> 📌 **La guía oficial vive en el repo [`.github`](https://github.com/GDG-Tarija/.github/blob/master/docs/README.md)**. Esta wiki es el punto de entrada: los cambios a las reglas se proponen por PR en ese repo, no editando la wiki.

## Lo esencial en 30 segundos

1. Todo trabajo empieza con un **item (WI) en [GitHub Projects](https://github.com/orgs/GDG-Tarija/projects/1)**.
2. Crea una rama desde `develop` con el número del WI: `feat/42-login-page` (en la landing: `devfest2026/42-speakers-section`).
3. Haz commits con el formato `type(scope): description`.
4. Abre un **PR hacia `develop`** con `Closes #42`.
5. Con **1 aprobación** de un organizer o de la mayoría del equipo de desarrollo, se hace **squash merge**.
6. Cuando `develop` está estable, se pasa a producción con un PR de release y se crea una **release**.

> Ramas, commits y títulos de PR se escriben **en inglés**.

## Flujo normal

![Flujo normal](https://raw.githubusercontent.com/GDG-Tarija/.github/master/docs/img/branching-normal.png)

## Hotfix

Solo para bugs urgentes en producción. Todo lo demás sigue el flujo normal.

![Hotfix](https://raw.githubusercontent.com/GDG-Tarija/.github/master/docs/img/branching-hotfix.png)

## Páginas de la guía

| Página | Contenido |
| --- | --- |
| [📋 Work Items](https://github.com/GDG-Tarija/.github/blob/master/docs/work-items.md) | Cómo usar GitHub Projects (estados, prioridad, tamaño) |
| [🌿 Ramas](https://github.com/GDG-Tarija/.github/blob/master/docs/branches.md) | Ramas principales y cómo nombrar tu rama |
| [✍️ Commits](https://github.com/GDG-Tarija/.github/blob/master/docs/commits.md) | Formato de los mensajes de commit |
| [🔀 Pull Requests](https://github.com/GDG-Tarija/.github/blob/master/docs/pull-requests.md) | Cómo abrir, revisar y mergear un PR |
| [🚀 Releases](https://github.com/GDG-Tarija/.github/blob/master/docs/releases.md) | Versionado (SemVer), releases y hotfix |
| [🤖 Agentes de IA](https://github.com/GDG-Tarija/.github/blob/master/docs/ai-agents.md) | Reglas para Claude, Copilot, Cursor, etc. |

## Repos de la org

| Repo | Producción | Integración |
| --- | --- | --- |
| [gdg-tarija](https://github.com/GDG-Tarija/gdg-tarija) (landing) | `master` | `develop` |
| [eventos-gdg-tarija](https://github.com/GDG-Tarija/eventos-gdg-tarija) | `main` | `dev` |
| [back-office-gdg-tarija](https://github.com/GDG-Tarija/back-office-gdg-tarija) | `main` | `dev` |

## ¿Dudas?

Pregunta en el issue relacionado o en el grupo del equipo (WhatsApp/Discord).

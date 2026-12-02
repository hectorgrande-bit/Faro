# AGENTS.md

Manual de trabajo para cualquier agente (y persona) que colabore en este repositorio. Léelo antes de empezar cada tarea.

## Qué es

**Faro** es el design system de **SavePoint**, una app social de reseñas de videojuegos. En SavePoint cada persona registra los juegos a los que ha jugado, los puntúa, escribe reseñas, crea listas (pendientes, para comprar…), sube fotos de sus juegos, sigue a otros usuarios y comenta las reseñas de sus amigos.

Faro reúne los fundamentos visuales (tokens), los componentes y las pautas de uso que dan forma a la interfaz de SavePoint, para que todo el producto sea coherente y accesible.

## Tecnología

- **React con TypeScript**, usando **Vite** como herramienta de desarrollo y compilación.
- **Tailwind CSS** para los estilos.
- **Tabler Icons** para los iconos.
- **Ninguna librería de componentes**: todos los componentes se crean desde cero. No añadas dependencias como MUI, Chakra, shadcn/ui, Radix, Headless UI o similares.
- **Storybook** para ver y documentar los componentes uno a uno. Se publica solo en GitHub Pages (https://hectorgrande-bit.github.io/Faro/) cada vez que algo cambia en `main`, con la GitHub Action `.github/workflows/storybook.yml`.

## Comandos

| Comando | Qué hace |
|---|---|
| `npm run dev` | Arranca la app en http://localhost:6001 |
| `npm run storybook` | Arranca Storybook en http://localhost:6006 |
| `npm run lint` | Revisa el código y avisa de fallos |
| `npm run build` | Comprueba los tipos y prepara la versión final de la app |
| `npm run build-storybook` | Prepara la versión publicable de Storybook |

Los puertos son fijos: si el 6001 o el 6006 están ocupados, el comando da un error en lugar de cambiarse a otro puerto. No cambies este comportamiento.

## Dónde va cada cosa

- `src/screens/`: las pantallas, una por archivo, con la pantalla exportada por defecto (`export default`). Aparecen solas en el menú de la app con el nombre del archivo, y cada una tiene su dirección: `src/screens/antes.tsx` se abre en http://localhost:6001/#/antes. Toda pantalla nueva va aquí y se construye con los componentes de `src/components/`.
- `src/App.tsx`: el índice de la app. Muestra el menú de arriba y la página elegida. No hace falta tocarlo para añadir una pantalla.
- `src/TailwindPage.tsx`: la página «Tailwind», con los valores que Tailwind trae por defecto (http://localhost:6001/#/tailwind). Es la que se abre si la dirección está vacía o no existe.
- `src/components/`: los componentes, uno por archivo (`Button.tsx`), y su historia al lado (`Button.stories.tsx`). `src/components/index.ts` los exporta todos.
- `docs/componentes.md`: la tabla de estado de los componentes. Es la **única fuente**: no copies su contenido en ningún otro sitio.
- `src/stories/Status.mdx`: la página Status de Storybook. Solo lee `docs/componentes.md` y lo pinta; no escribas la tabla aquí.
- `.storybook/`: la configuración de Storybook.

## Decisiones

Las decisiones del design system viven en `docs/adr/`, una por archivo (los ADR, registros de decisión).

- **Léelas antes de proponer cualquier cambio** que afecte al alcance de Faro o a sus principios.
- **Nunca las contradigas sin escribir un ADR nuevo.** Si un cambio va en contra de una decisión, primero se propone un ADR nuevo que la sustituya, y el ADR antiguo no se reescribe.
- **Cada ADR nuevo se apunta en esta lista en la misma PR** en la que se crea.

| ADR | Qué decide | Estado |
|---|---|---|
| [ADR-001 · Alcance y principios](docs/adr/001-alcance.md) | Alcance de Faro (solo web, una marca, modo claro, `violet-800` como color de marca, WCAG 2.2 AA), tokens en dos niveles y los cinco principios comprobables | Aceptado |

## Cómo trabajamos

- **Idioma**: todo en español (conversación, commits, PR, documentación y comentarios).
- **Ramas y PR**: a partir de ahora, cada cambio se hace siempre en una rama propia y se propone mediante una pull request. No se sube nada directamente a `main`.
- **Explicaciones sin jerga**: al describir los cambios (en la conversación y en la PR), explica qué has hecho y por qué en un lenguaje claro, que se entienda sin conocimientos técnicos.
- **Dependencias**: si cambias `package.json`, actualiza también `package-lock.json` en la misma PR.
- **Componentes nuevos**: en la misma PR en la que crees un componente, añade su historia (`NombreComponente.stories.tsx`, con sus variantes y estados), expórtalo en `src/components/index.ts` y añade su fila en `docs/componentes.md`. Si cambias un componente, actualiza también su historia.
- **Antes de abrir una PR**: comprueba que `npm run lint`, `npm run build` y `npm run build-storybook` terminan sin errores.

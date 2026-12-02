# ADR-001 · Alcance y principios

- **Autor:** Héctor
- **Fecha:** 2 de diciembre de 2026

> Un ADR (*Architecture Decision Record*) es un registro de decisión: deja por escrito qué decidimos, por qué y qué supone. Si más adelante la decisión cambia, no se reescribe este documento: se crea un ADR nuevo que lo sustituye.

## Estado

**Aceptado.** Desde ahora, todo el trabajo en Faro sigue este documento.

## Contexto

**Faro** es el design system de **SavePoint**, una app social de reseñas de videojuegos. Hoy tiene:

- Cuatro componentes propios: `Button`, `Input`, `Card` y `Badge`.
- Un catálogo en Storybook, publicado en GitHub Pages.
- Una primera pantalla, la del asistente (`src/screens/antes.tsx`).

Está hecho con React y TypeScript, Tailwind CSS para los estilos y Tabler Icons para los iconos, sin ninguna librería de componentes.

Hasta ahora Faro **no tenía reglas**. Los componentes y la pantalla se hicieron con la paleta y las escalas que Tailwind trae por defecto, y cada decisión se tomó en el momento. La auditoría (`docs/audit.md`) muestra a qué ha llevado eso:

- **No hay colores con significado.** Cada color está escrito a mano dentro de cada componente. El violeta de marca aparece en cuatro tonos distintos y el rojo de «error» o «peligro» en tres (sección 2).
- **No hay una regla de formas.** Cada componente tiene un redondeo de esquinas distinto (`full`, `xl`, `lg` y `md`) y los iconos usan tamaños y grosores de trazo diferentes (secciones 2 y 3).
- **Los nombres no son coherentes.** `Badge` usa `color` donde los demás usan `variant`, y `Card` usa `padding` donde los demás usan `size` (sección 4).
- **La primera pantalla se salió de los componentes.** Introdujo colores que ningún componente usa, rehízo a mano piezas como un avatar, un estado vacío o un menú con aspecto de botón, y mezcló nombres en español y en inglés (sección 5, «Prueba sin reglas»).
- **Hay huecos de accesibilidad.** La tarjeta `interactive` no se puede usar con el teclado (sección 4).

Para comparar más adelante, el estado de Faro antes de este ADR queda guardado en la rama `antes`.

## Decisión

### Alcance

| Tema | Decisión |
|---|---|
| Plataforma | Solo la **web** de SavePoint. Faro no cubre apps nativas ni otros productos |
| Marcas | **Una sola marca**: SavePoint |
| Tema | Solo **modo claro**. El modo oscuro queda fuera por ahora |
| Tecnología | **React con TypeScript**, **Tailwind CSS** para los estilos y **Tabler Icons** para los iconos. **Componentes propios**: ninguna librería de componentes |
| Color de marca | **`violet-800`** |
| Accesibilidad | **WCAG 2.2 nivel AA** en todo |

### Tokens en dos niveles

Los valores visuales se organizan en dos niveles:

1. **Primitivos**: la paleta y las escalas de Tailwind (`violet-800`, `gray-500`, `rounded-lg`…). Son la materia prima. **Solo se usan para definir los tokens semánticos.**
2. **Semánticos**: nombres que dicen **para qué** sirve un valor, no cómo es. Por ejemplo, `primary` (el color de marca, que apunta a `violet-800`), `danger`, `text-muted`, `border` o `surface`. **Son los únicos que pueden usar los componentes y las pantallas.**

Así, cambiar el color de marca será cambiar una sola línea, y cada color tendrá un significado que se puede comprobar.

### Principios

Cada principio se puede comprobar de una de dos formas: **revisando el código** o **mirándolo en Storybook**. Así, saber si se cumple no depende de la opinión de nadie.

**1. Todo valor visual sale de un token semántico.**
Colores, tamaños de texto, radios, sombras y tamaños de icono se toman siempre de un token semántico. Nunca se usan la paleta de Tailwind ni valores escritos a mano. Los espacios usan solo la escala de Tailwind (pasos de 4 px), nunca valores inventados.

**2. Las pantallas no tienen estilo propio: solo combinan componentes y los colocan.**
Una pantalla se construye con los componentes de `src/components/`. Las únicas clases de Tailwind permitidas en `src/screens/` son estas, las **de colocación**:
- distribución: `flex`, `grid`, `flex-col`, `flex-row`, `flex-1`, `grid-cols-*`, `items-*`, `justify-*`, `shrink-0`;
- separación y márgenes: `gap-*`, `p*-*`, `m*-*`, `space-*`;
- ancho y alto del bloque: `w-full`, `h-full`, `min-h-0`, `max-w-*`, `mx-auto`;
- desplazamiento: `overflow-*`.

Cualquier otra clase, por ejemplo de color, tipografía, borde, radio, sombra o tamaño fijo como `size-8`, solo puede estar dentro de un componente. Si una pantalla necesita una pieza que no existe, primero se crea como componente, con su historia.

**3. El código se nombra en inglés, con un vocabulario único de opciones.**
Componentes, opciones (*props*), variantes, tipos y funciones van en inglés. La documentación, los comentarios, los commits y las PR, en español. Cuando un componente tiene una de estas ideas, la llama siempre igual:

| Idea | Nombre obligatorio |
|---|---|
| Estilo | `variant` |
| Tamaño | `size` |
| Icono | `icon` |
| Lado del icono | `iconPosition` |
| Cargando | `loading` |
| Desactivado | `disabled` |
| Acción o evento | `on` + verbo en inglés (`onSelect`, `onSend`) |

**4. Contraste, teclado, foco y nombres cumplen WCAG 2.2 AA.**
- **Contraste**: cada pareja de tokens de texto y fondo llega a 4,5:1, y cada borde, icono o control a 3:1 sobre su fondo.
- **Teclado**: todo lo que se puede pulsar se alcanza con la tecla Tab y se activa con Intro o Espacio.
- **Foco**: al llegar con el teclado, el elemento muestra un contorno visible.
- **Nombre**: todo control tiene un nombre para el lector de pantalla (su texto visible, una `label` o un `aria-label`).

**5. Ningún componente existe sin su historia y su fila de estado.**
Cada componente tiene, en la misma PR, una historia de Storybook con todas sus variantes, tamaños y estados, y una fila en `docs/componentes.md`.

#### Cómo se comprueba cada principio

| Principio | Cómo se comprueba | Dónde |
|---|---|---|
| 1. Todo valor visual sale de un token | En `src/components/` y `src/screens/` no aparece ninguna clase de la paleta de Tailwind (`violet-800`, `gray-500`…), ningún color hexadecimal (`#…`), ningún valor entre corchetes (`[…]`) ni ningún número suelto como tamaño de icono (`size={18}`). La paleta solo aparece en el archivo donde se definen los tokens | Revisando el código |
| 2. Las pantallas no tienen estilo propio | Cada clase de Tailwind de `src/screens/` está en la lista de clases de colocación del principio 2. Las pantallas no definen piezas con clases propias: todo lo que se ve sale de un componente de `src/components/` | Revisando el código |
| 3. Código en inglés y vocabulario único | Ninguna opción, variante ni función tiene un nombre en español. En la tabla de opciones de cada componente en Storybook, el estilo se llama `variant`, el tamaño `size`, etc., según la tabla del principio 3 | Revisando el código y mirándolo en Storybook |
| 4. Contraste, teclado, foco y nombres (WCAG 2.2 AA) | **Contraste**: el archivo de tokens anota el contraste de cada pareja de texto y fondo, y ninguna baja de 4,5:1 (3:1 en bordes e iconos). **Teclado y foco**: en cada historia, al recorrerla con Tab, cada elemento pulsable recibe un contorno visible y se activa con Intro o Espacio. **Nombre**: en el código, cada `button`, `input` o enlace tiene texto visible, `label` o `aria-label` | Revisando el código (contraste y nombres) y mirándolo en Storybook (teclado y foco) |
| 5. Historia y fila de estado | Cada `src/components/Nombre.tsx` tiene su `Nombre.stories.tsx` y una fila en `docs/componentes.md`. En Storybook, cada valor de `variant` y de `size` del componente aparece en alguna historia | Revisando el código y mirándolo en Storybook |

### Forma de trabajar

Esto no es un principio, porque no se puede comprobar en el código ni en Storybook, pero también forma parte de la decisión: **antes de construir una pieza nueva, se avisa a Héctor y se decide juntos si tiene que ser un componente.**

## Consecuencias

### Lo que ganamos

- **Coherencia comprobable**: se puede revisar una PR contra cinco principios concretos, no contra el gusto de cada uno.
- **Cambios baratos**: cambiar el color de marca o un radio será tocar un token, no buscar en todos los archivos.
- **Pantallas más rápidas y predecibles**: si las pantallas solo combinan componentes, todas se parecen entre sí y no se inventan piezas por el camino.
- **Un punto de comparación**: la rama `antes` y la sección 5 de la auditoría sirven para medir si las reglas funcionan.

### Lo que cuesta

- **Más trabajo al principio**: hay que crear los tokens antes de seguir haciendo pantallas.
- **Menos libertad en las pantallas**: cualquier pieza nueva pasa por una conversación antes de construirse.
- **Revisiones más largas**: en cada PR que toque un componente hay que recorrer sus historias con el teclado en Storybook, mientras no haya una herramienta automática.

### Trabajo pendiente para cumplir este ADR

Con lo que hay hoy en el repositorio, ninguno de los cinco principios se cumple del todo. Para cumplirlos hay que:

1. **Crear los tokens semánticos** (color, tipografía, radios, sombras y tamaños de icono) en Tailwind, con `primary` apuntando a `violet-800`, y anotar junto a cada pareja de color de texto y fondo su contraste.
2. **Pasar los cuatro componentes a tokens**, sin colores de la paleta escritos dentro.
3. **Unificar los nombres**: por ejemplo, `color` de `Badge` pasa a `variant`, y se revisa `padding` de `Card`.
4. **Arreglar los fallos de accesibilidad conocidos**:
   - la tarjeta `interactive` no se puede usar con el teclado;
   - el texto de ejemplo y el icono del campo de texto (`gray-400`) no llegan al contraste mínimo.
5. **Decidir qué piezas de la pantalla de asistente pasan a ser componentes**: avatar, estado vacío, indicador de carga, separador, cabecera de pantalla, burbuja de mensaje y enlace con aspecto de botón.
6. **Rehacer la pantalla de asistente siguiendo las reglas**, en `src/screens/despues.tsx`, para compararla con `antes.tsx`.
7. **Añadir a `AGENTS.md` los cinco principios**, para que se apliquen en cada tarea.
8. **Valorar una herramienta automática de accesibilidad para Storybook**, que complemente la revisión a mano.

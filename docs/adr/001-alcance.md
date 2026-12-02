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

Cada principio tiene una forma de comprobar si se cumple, para que no dependa de la opinión de nadie.

**1. Todo valor visual sale de un token semántico.**
Colores, tamaños de texto, radios, sombras y tamaños de icono se toman siempre de un token semántico. Nunca se usan la paleta de Tailwind ni valores escritos a mano. Los espacios usan solo la escala de Tailwind (pasos de 4 px), nunca valores inventados.
- *Cómo se comprueba:* en `src/components/` y `src/screens/` no aparece ninguna clase de la paleta de Tailwind (`violet-800`, `gray-500`, `red-700`…), ningún color hexadecimal (`#…`), ningún valor entre corchetes (`[…]`) ni ningún número suelto como tamaño de icono. Los colores de la paleta solo aparecen en el archivo donde se definen los tokens.

**2. Las pantallas solo combinan componentes y colocan.**
Una pantalla se construye con los componentes de Faro. Las únicas clases de Tailwind permitidas en una pantalla son las **de colocación**: distribución en filas, columnas y rejillas, separación entre bloques, márgenes, anchos y altos. Nunca colores, tipografía, bordes, radios ni sombras. Si una pantalla necesita una pieza que no existe, **se avisa antes de construirla** y se decide si debe ser un componente.
- *Cómo se comprueba:* en `src/screens/` no hay clases de color (`bg-`, `text-` de color, `border-` de color, `ring-`), de tipografía (`text-sm`, `font-semibold`…), de radio (`rounded-`) ni de sombra (`shadow-`). Cada PR que añade una pieza nueva enlaza la conversación en la que se decidió.

**3. El código se nombra en inglés y la documentación se escribe en español.**
Componentes, opciones (*props*), variantes, tipos y funciones van en inglés. Las acciones se nombran `on…` (`onSelect`, `onSend`). La misma idea se llama igual en todos los componentes: `variant` para el estilo, `size` para el tamaño, `icon` para el icono, `loading` para «cargando» y `disabled` para «desactivado». La documentación, los comentarios, los commits y las PR se escriben en español.
- *Cómo se comprueba:* ningún componente, opción o variante tiene un nombre en español, y ninguna opción repite con otro nombre una idea que ya tiene nombre en otro componente (por ejemplo, `color` en lugar de `variant`).

**4. Todo cumple WCAG 2.2 AA.**
El texto tiene un contraste de al menos 4,5:1 (3:1 si es grande), y los bordes, iconos y controles de al menos 3:1. Todo lo que se puede pulsar se puede usar también con el teclado, y el foco se ve siempre. Cada campo tiene un nombre que lee el lector de pantalla.
- *Cómo se comprueba:* cada PR que crea o cambia un componente o una pantalla pasa la lista de revisión de accesibilidad: recorrer con el tabulador, comprobar el contraste, ampliar al 200 % y escuchar con un lector de pantalla. Los tokens de color se eligen con su contraste ya comprobado.

**5. Ningún componente existe sin su historia y su fila de estado.**
Cada componente tiene, en la misma PR, una historia de Storybook con todas sus variantes, tamaños y estados, y una fila en `docs/componentes.md`.
- *Cómo se comprueba:* cada `src/components/Nombre.tsx` tiene su `Nombre.stories.tsx` y una fila en `docs/componentes.md`. Cada valor de `variant` y de `size` del componente aparece en alguna historia.

## Consecuencias

### Lo que ganamos

- **Coherencia comprobable**: se puede revisar una PR contra cinco principios concretos, no contra el gusto de cada uno.
- **Cambios baratos**: cambiar el color de marca o un radio será tocar un token, no buscar en todos los archivos.
- **Pantallas más rápidas y predecibles**: si las pantallas solo combinan componentes, todas se parecen entre sí y no se inventan piezas por el camino.
- **Un punto de comparación**: la rama `antes` y la sección 5 de la auditoría sirven para medir si las reglas funcionan.

### Lo que cuesta

- **Más trabajo al principio**: hay que crear los tokens antes de seguir haciendo pantallas.
- **Menos libertad en las pantallas**: cualquier pieza nueva pasa por una conversación antes de construirse.
- **Revisiones más largas**: la lista de accesibilidad se pasa a mano en cada PR mientras no haya una herramienta automática.

### Trabajo pendiente para cumplir este ADR

Con lo que hay hoy en el repositorio, ninguno de los cinco principios se cumple del todo. Para cumplirlos hay que:

1. **Crear los tokens semánticos** (color, tipografía, radios, sombras y tamaños de icono) en Tailwind, con `primary` apuntando a `violet-800`.
2. **Pasar los cuatro componentes a tokens**, sin colores de la paleta escritos dentro.
3. **Unificar los nombres**: por ejemplo, `color` de `Badge` pasa a `variant`, y se revisa `padding` de `Card`.
4. **Arreglar los fallos de accesibilidad conocidos**:
   - la tarjeta `interactive` no se puede usar con el teclado;
   - el texto de ejemplo y el icono del campo de texto (`gray-400`) no llegan al contraste mínimo.
5. **Decidir qué piezas de la pantalla de asistente pasan a ser componentes**: avatar, estado vacío, indicador de carga, separador, cabecera de pantalla, burbuja de mensaje y enlace con aspecto de botón.
6. **Rehacer la pantalla de asistente siguiendo las reglas**, en `src/screens/despues.tsx`, para compararla con `antes.tsx`.
7. **Añadir a `AGENTS.md` los cinco principios**, para que se apliquen en cada tarea.
8. **Valorar una herramienta automática de accesibilidad para Storybook**, que complemente la revisión a mano.

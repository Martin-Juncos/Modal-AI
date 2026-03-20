# Modal AI

Demo visual de modales animados hecha con `HTML` y `CSS`, sin JavaScript. El proyecto muestra 8 formas distintas de abrir una ventana modal usando `checkbox` ocultos, `label` enlazados por `for/id` y selectores CSS con `:checked`.

Ejemplo publicado:
<https://martin-juncos.github.io/Modal-AI/>

## Estructura del proyecto

```text
Modal AI/
├─ index.html
├─ style.css
└─ assets/
   └─ avatar.png
```

## Cómo funciona el código

La idea central del proyecto es abrir y cerrar modales sin JavaScript.

1. En `index.html` se definen varios `input type="checkbox"` ocultos.
2. Cada botón visual es en realidad un `label` conectado a uno de esos `checkbox`.
3. Cuando el usuario hace clic en el `label`, el `checkbox` cambia a `checked`.
4. En `style.css`, los selectores como `#modal-fade:checked ~ .modal--fade` activan la visibilidad y la animación del modal correspondiente.

Ese patrón se repite para los 8 modales, el modo claro y el modo vertical `9:16`.

## Archivo `index.html`

`index.html` organiza la página en cuatro bloques principales:

- Toggles ocultos: controlan tema, modo reel y apertura de cada modal.
- Cabecera: muestra avatar, nombre del perfil y switch de tema.
- Grilla de disparadores: contiene los 8 botones que abren los modales.
- Modales: cada uno tiene overlay, caja, botón de cierre, título, texto y acciones.

La estructura base de cada modal es esta:

```html
<div class="modal modal--fade">
  <label for="modal-fade" class="modal__overlay"></label>
  <div class="modal__box">
    <label for="modal-fade" class="modal__close">&times;</label>
    <h2 class="modal__title">...</h2>
    <p class="modal__text">...</p>
    <div class="modal__actions">...</div>
  </div>
</div>
```

### Qué hace cada parte

- `modal__overlay`: oscurece el fondo y también sirve para cerrar el modal.
- `modal__box`: contiene el contenido principal.
- `modal__close`: cierra el modal al volver a cambiar el `checkbox`.
- `modal__actions`: agrupa los botones finales.

## Archivo `style.css`

`style.css` concentra toda la lógica visual:

- Variables CSS en `:root` para colores, sombras, bordes y degradados.
- Diseño general del fondo, tarjeta central y botones.
- Reglas para modo claro con `#theme-toggle:checked`.
- Reglas para formato vertical `9:16` con `#reel-toggle:checked`.
- Estilos base reutilizables para todos los modales.
- Animaciones individuales para cada variante.

## Explicación de los distintos modales

Todos comparten la misma base visual, pero cambian la propiedad `transform`, `opacity`, `filter` o `backdrop-filter` al activarse.

### 1. Fade In

- Selector principal: `#modal-fade:checked ~ .modal--fade`
- Efecto: el modal aparece solo con opacidad.
- Técnica: `opacity: 0` a `opacity: 1`.
- Idea visual: es la transición más simple y limpia.

### 2. Slide Up

- Selector principal: `#modal-slide:checked ~ .modal--slide`
- Efecto: la caja sube desde la parte inferior de la pantalla.
- Técnica: `transform: translateY(100vh)` a `translateY(0)`.
- Idea visual: transmite entrada dinámica y rápida.

### 3. Scale

- Selector principal: `#modal-scale:checked ~ .modal--scale`
- Efecto: el modal aparece creciendo desde un tamaño pequeño.
- Técnica: `transform: scale(0.4)` a `scale(1)`.
- Idea visual: genera sensación de “pop” o rebote suave.

### 4. Swing

- Selector principal: `#modal-swing:checked ~ .modal--swing`
- Efecto: entra como si colgara desde arriba.
- Técnica: `rotateX(-60deg)` y `translateY(-40px)` hasta volver a posición normal.
- Idea visual: simula un péndulo o una tarjeta articulada.

### 5. Flip

- Selector principal: `#modal-flip:checked ~ .modal--flip`
- Efecto: gira en 3D sobre el eje `Y`.
- Técnica: `rotateY(-90deg)` a `rotateY(0deg)`.
- Idea visual: parece una tarjeta que se da vuelta.

### 6. Blur

- Selector principal: `#modal-blur:checked ~ .modal--blur`
- Efecto: el fondo se desenfoca y el modal entra nítido.
- Técnica: usa `backdrop-filter: blur(...)`, `filter: blur(...)` y `scale(...)`.
- Idea visual: aporta profundidad y un look más moderno.

### 7. Unfold

- Selector principal: `#modal-down:checked ~ .modal--down`
- Efecto: el modal se despliega como una tarjeta doblada.
- Técnica: `scaleY(0.01) scaleX(0.5)` a tamaño completo.
- Idea visual: sugiere apertura o expansión vertical.

### 8. Rotate

- Selector principal: `#modal-rotate:checked ~ .modal--rotate`
- Efecto: aparece girando y creciendo al mismo tiempo.
- Técnica: `scale(0.5) rotate(-180deg)` a `scale(1) rotate(0deg)`.
- Idea visual: es la entrada más llamativa del conjunto.

## Modo claro y modo 9:16

Además de los modales, el proyecto incluye dos extras interesantes:

- `theme-toggle`: cambia variables CSS para pasar de un tema oscuro a uno claro.
- `reel-toggle`: ajusta tamaños, espacios y anchos para presentar la demo en formato vertical tipo reel.

Esto hace que el proyecto no solo enseñe animaciones, sino también uso avanzado de estados CSS.

## Puntos técnicos importantes

- El proyecto demuestra muy bien cómo manejar interacción básica sin JavaScript.
- La reutilización de clases como `modal`, `modal__box`, `btn` y `modal__actions` evita repetir estilos.
- El uso de variables CSS facilita cambiar colores y mantener coherencia visual.
- Las animaciones están separadas por variante, lo que vuelve el código fácil de extender.

## Observaciones del código actual

Hay algunos selectores que no coinciden exactamente entre `HTML` y `CSS`, por ejemplo:

- En el HTML aparece `theme-switch_icon`, pero en CSS se define `theme-switch__icon`.
- En CSS se usan selectores como `.modal_box` y `.modal_close`, mientras que en el HTML las clases reales son `.modal__box` y `.modal__close`.

Eso significa que ciertas transiciones internas o estilos menores pueden no aplicarse como se espera. La lógica principal de apertura de los modales sí está claramente planteada y se entiende bien.

## Cómo abrir el proyecto

Solo hace falta abrir `index.html` en el navegador.

Si quieres una experiencia más parecida a una publicación web, también puedes levantarlo con una extensión como Live Server en VS Code.

## Resumen

Este proyecto es una buena referencia para aprender:

- cómo abrir modales sin JavaScript,
- cómo usar `:checked` para manejar estados visuales,
- cómo reutilizar una estructura base para varias animaciones,
- y cómo combinar diseño, interacción y responsividad solo con CSS.

Hecho por el Prof. Mercho con mucho 💖 y ☕

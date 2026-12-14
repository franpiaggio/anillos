# Cómo construir una escena con fragment shaders

Una guía para pasar de una idea visual a una escena procedural que se pueda mover en tiempo real. El [ejemplo mínimo](examples/minimal.glsl) dibuja una esfera y un anillo. Se puede ejecutar con el visor de este repositorio.

## 1. Fijá el plano

Describí qué tiene que verse en el primer cuadro, la paleta, la fuente de luz y el recorrido de cámara. Elegí una resolución horizontal y otra vertical. Una referencia visual sirve para decidir composición, escala y contraste; el shader debe reconstruir esos rasgos mediante geometría y funciones.

Antes de sumar detalle, comprobá que la silueta y el encuadre funcionen con colores planos. Si la escena se entiende sólo cuando se mueve, revisá el primer cuadro.

## 2. Resolvé la visibilidad

Para cada píxel, armá un rayo `ro + t * rd` desde la cámara. Calculá dónde corta cada objeto y conservá el menor `t` positivo. En el [ejemplo](examples/minimal.glsl), el rayo puede tocar una esfera y el plano de un anillo. La comparación de distancias decide qué queda adelante.

En una escena nueva, empezá con dos o tres objetos y depurá las intersecciones antes de escribir materiales. Comprobá también los casos límite: rayo paralelo al plano, discriminante negativo, cámara dentro del objeto y superficies casi coincidentes.

## 3. Separá geometría, material y luz

La intersección da un punto y una normal. El material usa coordenadas locales de ese punto. Por ejemplo, latitud para bandas de un planeta y radio para franjas de un anillo. La iluminación usa la normal y la dirección de la luz. Separar estas funciones hace posible corregir una tormenta sin alterar la silueta o la órbita.

Para el detalle procedural, usá escalas distintas con propósitos distintos: una para formas grandes, otra para estructura intermedia y otra para grano fino. Reservá la exposición y el mapeo de tono para el final, después de componer los objetos.

## 4. Hacé que el detalle sobreviva al movimiento

Una línea de grosor fijo en el mundo puede quedar más fina que un píxel al alejar la cámara. Medí su ancho en pantalla con una derivada como `fwidth` o estimá el tamaño del píxel en la superficie. Suavizá bordes con `smoothstep` y reducí el detalle de las octavas que ya no se pueden resolver. Probá el shader quieto y en movimiento. Las estrellas, los anillos finos y los reflejos revelan el parpadeo enseguida.

## 5. Separá los relojes

Usá un tiempo para la animación del material y otro para el recorrido de cámara. Cuando alguien arrastra, puede detenerse el recorrido sin congelar las nubes. Al pausar, el material se detiene, pero el dibujo debe actualizarse si la persona mueve la cámara. Limitá giro y zoom para que la cámara no atraviese objetos ni pierda el sujeto.

## 6. Compará el mismo cuadro

Guardá un cuadro de referencia y repetí la prueba al cambiar el shader. Revisá apertura, mitad de toma, zoom, cámara desplazada y pantalla vertical. Si cambia algo inesperado, comprobá primero intersecciones, normales y precisión; después material e iluminación.

En este proyecto, `shaders/*.glsl` contiene las escenas, `orbit.js` maneja cámara y tiempos, `engines.js` conecta los motores, y `compile.mjs` genera WGSL con Naga. Para probar el ejemplo en una copia local:

```bash
cp shaders/calipso.glsl /tmp/calipso-original.glsl
cp examples/minimal.glsl shaders/calipso.glsl
python3 -m http.server 8000
```

Abrí `http://localhost:8000/?motor=webgl#calipso`. Para comprobar WebGPU, ejecutá `node compile.mjs` con Naga en el PATH y abrí `http://localhost:8000/#calipso`. Restaurá `shaders/calipso.glsl` después de la prueba. Las dos vistas deberían conservar la misma geometría, orden de capas y color; pequeñas diferencias numéricas son normales.

## Si se lo pedís a un agente

Dale un objetivo visual concreto, un encuadre de referencia, las dos relaciones de aspecto y el movimiento esperado. Pedile primero una versión con geometría y oclusión correctas. Después agregá material e iluminación. Solicitá cuadros de prueba de apertura, mitad del recorrido, zoom y cámara movida, junto con el código ejecutable. Corregí un problema visible por vez.

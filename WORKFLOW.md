# Workflow para construir escenas con fragment shaders

Esta guía sirve para pedirle a un agente una escena procedural que corra en el navegador. Los ejemplos usan un planeta con anillos, pero el método también sirve para túneles, paisajes, fluidos o arquitectura.

## 1. Definí el plano y el contrato de entrada

Antes de programar, fijá el encuadre, la paleta, el movimiento y qué objeto debe quedar delante de cuál. Elegí una resolución de prueba y una segunda relación de aspecto. Pedí un fragment shader que reciba resolución, tiempo y parámetros de cámara, y devuelva un color por píxel. Mantené los parámetros visuales juntos al principio del archivo para poder iterar sin buscar constantes por todo el código.

Empezá por una imagen quieta. Una escena que sólo funciona gracias al movimiento suele esconder problemas de composición.

## 2. Construí la geometría antes del detalle

Por cada píxel, calculá un rayo desde la cámara. Intersectalo con las formas principales y conservá las distancias positivas más cercanas. Para una esfera con centro `c` y radio `r`, usando `oc = ro - c` y un rayo normalizado `rd`:

```glsl
float b = dot(oc, rd);
float d = b*b - dot(oc, oc) + r*r;
float tSphere = d < 0.0 ? 1e20 : -b - sqrt(d);
```

Si la cámara puede entrar en la esfera, comprobá también la raíz `-b + sqrt(d)`. Para un plano de normal `n` que pasa por `c`, calculá `tPlane = dot(c-ro,n)/dot(rd,n)` sólo cuando el denominador no esté cerca de cero. Un anillo es la porción de ese plano cuyo radio queda entre dos límites. La distancia de impacto decide si un anillo pasa por delante o detrás del planeta.

Dibujá primero sólo siluetas y colores planos. Si la oclusión falla ahí, el ruido y los brillos la van a hacer más difícil de corregir.

## 3. Separá forma, material y luz

La intersección determina dónde está el punto visible. Usá su normal y coordenadas locales para evaluar el material. Por ejemplo, una esfera puede usar latitud y longitud para bandas, tormentas y continentes. Un plano anular puede usar su radio y ángulo para franjas, huecos y pequeños fragmentos. Evitá que el mismo ruido controle todos los elementos. Cada escala de detalle necesita una función clara.

Sumá la luz después de tener el material. Un modelo simple usa `max(dot(normal, sun), 0.0)`, luz ambiente tenue y una contribución aparte para la atmósfera o el borde. Conservá valores de color sin comprimir durante la composición y aplicá exposición y mapeo de tono al final. Así podés ajustar las luces sin lavar todo el cuadro.

## 4. Tratá el tamaño de píxel como una variable

Los bordes geométricos, las bandas finas y las estrellas se rompen si tienen un espesor fijo en coordenadas del mundo. Estimá el ancho de un píxel en esa superficie o usá `fwidth` sobre la cantidad que vas a umbralizar. Mezclá con `smoothstep(edge-width, edge+width, value)`. Atenuá las octavas de ruido cuya frecuencia ya supera el detalle que la pantalla puede resolver.

Probá el shader lejos y cerca, quieto y en movimiento. Buscá parpadeo en anillos, líneas diagonales, reflejos y puntos diminutos.

## 5. Animá sin perder la posibilidad de explorar

Usá un reloj para el material y otro para la trayectoria de cámara. El material puede seguir animado cuando alguien arrastra la vista. Expresá la cámara como una posición y una base ortogonal de dirección, derecha y arriba. Aplicá el giro y el zoom del usuario sobre una toma base, con límites que no atraviesen la geometría o pierdan el sujeto.

La acción de pausar detiene el reloj de la escena, pero debe permitir volver a dibujar cuando cambie la cámara. Una captura compartible debería guardar escena, tiempo, giro y zoom.

## 6. Iterá con comparaciones concretas

Renderizá siempre el mismo cuadro de referencia después de cada cambio importante. Sumá al menos un acercamiento, una vista alejada y una imagen vertical. Cambiá un grupo de parámetros por vez. Antes de dar una escena por terminada, comprobá:

- Que el centro de interés siga visible durante toda la toma.
- Que las superficies se tapen en el orden correcto.
- Que los detalles finos no parpadeen y los degradados no formen bandas obvias.
- Que la primera imagen tenga una composición clara.
- Que funcione a una resolución y rendimiento razonables en móvil.

Si un cuadro se ve bien y el siguiente se rompe, inspeccioná primero intersecciones, normales, precisión y límites de cámara. Ajustar el color suele ocultar el síntoma por un momento.

## Aplicarlo en este repo

Cada `shaders/*.glsl` implementa `mainImage`. `engines.js` entrega resolución, tiempo y cámara tanto a GLSL en WebGL 2 como a WGSL en WebGPU. `orbit.js` controla los dos relojes y las entradas del usuario. `compile.mjs` genera WGSL desde los GLSL mediante Naga. Después de cambiar un shader, compilá y revisá el mismo cuadro en ambos motores. Las imágenes en `stills/` son capturas para la interfaz y el respaldo cuando no hay GPU disponible.

Para pedir una escena nueva a un agente, pasale un encuadre de referencia o una descripción precisa, la relación de aspecto principal, una segunda relación de aspecto, el movimiento esperado y tres situaciones para comprobar: apertura, mitad del recorrido y cámara movida por el usuario.

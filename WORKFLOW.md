# Cómo se hizo

1. Partimos de un plano para cada escena. Definimos qué se ve, la posición de la cámara y qué tiene que cambiar durante la toma.
2. Construimos cada mundo en un fragment shader GLSL. Las superficies, los anillos y la luz se calculan por píxel.
3. Renderizamos cuadros de prueba y ajustamos composición, detalles y movimiento. Repetimos hasta que cada escena funcionó tanto en horizontal como en vertical.
4. Separamos el tiempo de la escena del tiempo de la cámara. Así se puede pausar, girar y acercar sin perder el encuadre de la toma.
5. Compilamos los GLSL a WGSL con Naga y comprobamos los resultados en WebGPU y WebGL 2.

Los archivos de `shaders/` contienen el código de cada escena. `orbit.js` coordina el recorrido y la cámara. `engines.js` conecta los shaders con los dos motores gráficos.

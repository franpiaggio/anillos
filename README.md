# Anillos

Once escenas hechas con fragment shaders. Cada una prueba una combinación de superficie, anillos, luz y movimiento de cámara. Se pueden recorrer y manipular en tiempo real.

[Ver la demo](https://franpiaggio.github.io/anillos/) · [Abrir en Siroco](https://franpiaggio.github.io/anillos/#siroco)

El visor usa WebGPU con shaders WGSL y recurre a WebGL 2 con GLSL si hace falta. Arrastrá para mover la cámara, pellizcá o usá la rueda para acercarte, y tocá una miniatura para cambiar de escena. `?stats=1` muestra el motor y los FPS.

## Ejecutar

```bash
git clone https://github.com/franpiaggio/anillos.git
cd anillos
python3 -m http.server 8000
```

Abrí http://localhost:8000. Los archivos WGSL ya están generados. Si modificás un GLSL, ejecutá `node compile.mjs` con Naga disponible en el PATH.

El proceso fue elegir un plano para cada mundo, construir sus formas y luz en GLSL, ajustar la cámara con renders de prueba y comprobar el resultado en WebGPU y WebGL 2. Las imágenes de `stills/` se usan para las miniaturas y la vista fija de respaldo.

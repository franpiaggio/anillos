# Anillos

Once escenas hechas con fragment shaders. Cada una prueba una combinación de superficie, anillos, luz y movimiento de cámara. Se pueden recorrer y manipular en tiempo real.

[Ver la demo](https://franpiaggio.github.io/anillos/) · [Comparar las capas de Calipso con vgpu](https://franpiaggio.github.io/anillos/vgpu/)

El visor usa WebGPU con shaders WGSL y recurre a WebGL 2 con GLSL si hace falta. Arrastrá para mover la cámara, pellizcá o usá la rueda para acercarte, y tocá una miniatura para cambiar de escena. `?stats=1` muestra el motor y los FPS.

## Ejecutar

```bash
git clone https://github.com/franpiaggio/anillos.git
cd anillos
python3 -m http.server 8000
```

Abrí http://localhost:8000. Los archivos WGSL ya están generados. Si modificás un GLSL, ejecutá `node compile.mjs` con Naga disponible en el PATH.

[Cómo se hizo](WORKFLOW.md). Las imágenes de `stills/` se usan para las miniaturas y la vista fija de respaldo.

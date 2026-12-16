# Anillo de ceniza

Un plano secuencia de 43 segundos en WebGL 2 y GLSL. La cámara sale de una ciudad orbital y sigue un pulso de luz por los anillos del planeta.

[Ver desde el comienzo](https://franpiaggio.github.io/anillos/ceniza/) · [Órbita](https://franpiaggio.github.io/anillos/ceniza/#orbita) · [Final](https://franpiaggio.github.io/anillos/ceniza/#final)

Arrastrá para mover la cámara. Tocá para pausar o seguir. Las flechas avanzan o retroceden un segundo y `R` vuelve al comienzo.

- [city.js](city.js) genera la geometría de las ciudades y el cinturón de asteroides.
- [shaders.js](shaders.js) calcula la trayectoria, las superficies, la luz y las partículas en la GPU.
- [main.js](main.js) conecta los controles con WebGL y ajusta la resolución según el tiempo que tarda cada cuadro.

Para correrlo en local, ejecutá `python3 -m http.server 8000` en esta carpeta y abrí [localhost:8000](http://localhost:8000/).

Los videos de `wide/` y `tall/` solo se cargan si el navegador no puede iniciar o mantener el render en tiempo real.

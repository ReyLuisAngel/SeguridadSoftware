### Descripción

Can you get the flag? Go to this website and see what you can discover. Instance: [http://xebec.cylabacademy.net:22918/](http://xebec.cylabacademy.net:22918/)

### Solución

1. Se abrió la instancia del reto; la página principal (`index.html`) solo mostraba texto sobre la directiva `#include`.
2. Se inspeccionaron los archivos enlazados en el `<head>`/`<body>`: `style.css` y `script.js`.
3. `style.css` contenía, al final, un comentario CSS con la primera mitad de la flag: `/* academy{1nclu51v17y_1of2_ */`
4. `script.js` contenía, al final, un comentario JS con la segunda mitad: `// f7w_2of2_64d6df37}`
5. Se unieron ambas mitades para formar la flag completa.

**Flag:** `academy{1nclu51v17y_1of2_f7w_2of2_64d6df37}`
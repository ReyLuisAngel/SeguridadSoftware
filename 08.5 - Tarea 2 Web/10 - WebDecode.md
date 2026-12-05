## Descripción
Do you know how to use the web inspector? Instance: [http://chatelaine.cylabacademy.net:21224/](http://chatelaine.cylabacademy.net:21224/) (sitio de ejemplo con Home/About/Contact)
### Solución

1. La página de inicio solo da pistas burlonas ("Keep Navigating", "Don't give up!").
2. La página `about.html` dice explícitamente "Try inspecting the page!! You might find it there".
3. Se inspeccionó el HTML completo de `about.html` y se encontró un atributo **no estándar** en una etiqueta `<section>`: `<section class="about" notify_true="YWNhZGVteXt3ZWJfc3VjYzNzc2Z1bGx5X2QzYzBkZWRfOWQ3MmE4ZjZ9">`
4. El valor es Base64; se decodificó con `atob(...)`: `academy{web_succ3ssfully_d3c0ded_9d72a8f6}`

**Flag:** `academy{web_succ3ssfully_d3c0ded_9d72a8f6}`

**Concepto clave:** el inspector de elementos (DevTools) revela todo el HTML real que recibe el navegador, incluyendo atributos personalizados/no usados visualmente que un desarrollador pudo dejar con datos sensibles codificados.
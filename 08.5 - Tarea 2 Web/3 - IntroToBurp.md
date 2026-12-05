### Descripción

This website puts a two-factor prompt between you and the flag. Register an account, then take a close look at the requests your browser is actually sending. Instance: [http://xebec.cylabacademy.net:42477/](http://xebec.cylabacademy.net:42477/)

### Solución

1. Se registró una cuenta de prueba en el formulario de `/` (Full Name, Username, Phone Number, City, Password — datos ficticios).
2. Al registrarse, la app redirige a `/dashboard`, que pide un código OTP (2FA) vía un formulario `POST` con el campo `otp`.
3. No hay forma de obtener el código real (no se filtra en cookies, localStorage ni en el HTML/headers de la respuesta).
4. Pista 1b del reto: "Cambia la forma de la petición, no el valor que escribes. El código del servidor no maneja bien una petición malformada."
5. Se envió el `POST /dashboard` cambiando el nombre del campo de `otp` a `otp[]` (convirtiéndolo en arreglo), en vez de mandar un código:

js

```js
fetch('/dashboard', {
  method: 'POST',
  headers: {'Content-Type': 'application/x-www-form-urlencoded'},
  body: 'otp[]=1234'
})
```

6. El backend no maneja bien la comparación cuando `otp` llega como arreglo en vez de string (falla "abierta" / fail-open) y responde con el mensaje de bypass exitoso y la flag.

**Flag:** `academy{#0TP_Bypvss_SuCc3$S_f182f0ef}`

**Concepto clave:** validar tipos de datos en el servidor, no solo valores — un parámetro inesperado (array en vez de string) puede romper la lógica de comparación y abrir un bypass de autenticación.
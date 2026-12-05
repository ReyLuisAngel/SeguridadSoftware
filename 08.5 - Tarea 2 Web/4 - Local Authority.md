### Descripción

Can you get the flag? Go to this website and see what you can discover. Instance: [http://xebec.cylabacademy.net:14064/](http://xebec.cylabacademy.net:14064/) ("Secure Customer Portal")

### Solución

1. La página principal es un formulario de login (`username`/`password`) que apunta a `login.php`.
2. `login.php` carga un script externo `secure.js` y tiene un script inline.
3. `secure.js` contiene la función de verificación **en texto plano**:

js

```js
function checkPassword(username, password) {
  if (username === 'admin' && password === 'strongPassword098765') { return true; }
  else { return false; }
}
```

→ Credenciales admin reveladas directamente en el JS del cliente. 4. El script inline de `login.php` muestra además la lógica completa: si `checkPassword` regresa `true`, rellena un campo oculto `adminFormHash` con el valor fijo `2196812e91c29df34f5e217cfd639881` y envía un formulario oculto (`id="hiddenAdminForm"`) por `POST` a `admin.php` con ese hash. 5. Como el hash es un valor **estático** (no depende de nada dinámico), no hace falta ni siquiera pasar por el login real: se envía directamente

js

```js
fetch('/admin.php', {
  method: 'POST',
  headers: {'Content-Type': 'application/x-www-form-urlencoded'},
  body: 'hash=2196812e91c29df34f5e217cfd639881'
})
```

6. `admin.php` responde con la flag.

**Flag:** `academy{j5_15_7r4n5p4r3n7_28ad420c}`

**Concepto clave:** nunca confiar en JavaScript del lado del cliente para decisiones de seguridad (autenticación, autorización) — todo lo que corre en el navegador puede leerse y ejecutarse manualmente, saltándose la lógica "de control".
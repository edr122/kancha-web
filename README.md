# kancha.site

Página pública de Kancha: inicio, política de privacidad, términos y condiciones, y cómo eliminar la cuenta.
Es HTML y CSS plano, sin compilación: lo que está en esta carpeta es lo que se publica.

| Ruta | Archivo | Para qué |
|---|---|---|
| `/` | `index.html` | Inicio. Google la pide para publicar el login con Google |
| `/privacidad/` | `privacidad/index.html` | Política de privacidad (Google Cloud y Google Play) |
| `/terminos/` | `terminos/index.html` | Copia de los términos de la app |
| `/eliminar-cuenta/` | `eliminar-cuenta/index.html` | Enlace de eliminación de cuenta que pide Google Play |

- Estilos: `css/kancha.css`, con los colores de la app. Fuente Plus Jakarta Sans servida desde `fonts/` (licencia OFL), sin Google Fonts.
- **Los términos deben ser iguales a los de la app** (`front-reservas/src/app/shared/components/terms-content.ts`). Si cambian allá, cambiar aquí el texto y la fecha.
- **La página de eliminar cuenta tiene que cargar siempre**: Google Play sanciona si el enlace falla.
- Para verla en local: `python -m http.server 8091` en esta carpeta y abrir http://127.0.0.1:8091.

## Publicar en GitHub Pages (una sola vez)

1. En GitHub, crear el repositorio **público** `kancha-web`, vacío (sin README).
2. Subir esta carpeta:
   ```
   git remote add origin https://github.com/<usuario>/kancha-web.git
   git push -u origin main
   ```
3. En el repo: **Settings → Pages**. Source: *Deploy from a branch*, rama `main`, carpeta `/ (root)`. Custom domain: `kancha.site` (ya está en el archivo `CNAME`).
4. En GoDaddy, **DNS de kancha.site**:
   - borrar el registro `A` de `@` que apunta a la página de estacionamiento ("Parked") y cualquier reenvío (*Forwarding*);
   - agregar cuatro registros `A` para `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153` y `185.199.111.153`;
   - registro `CNAME` para `www` → `<usuario>.github.io` (sin el nombre del repo).
   No dejar otros `A`, `AAAA` o `CNAME` en `@` ni en `www`: impiden el certificado HTTPS.
5. Verificar el dominio en GitHub (perfil → **Settings → Pages → Add a domain**): da un registro `TXT` para GoDaddy. Evita que otra cuenta use el dominio. Dejar ese `TXT` para siempre.
6. Cuando GitHub lo permita (hasta 24 h), marcar **Enforce HTTPS**.

Después, cada cambio se publica con `git push`.

## Google Cloud: sacar el login de Google del modo Prueba

1. **Google Search Console**: agregar la propiedad de dominio `kancha.site` y verificarla con el registro `TXT` que da (en GoDaddy).
2. **Google Cloud → Google Auth Platform → Branding** (proyecto `reservation-places`):
   - dominio autorizado: `kancha.site`;
   - página principal: `https://kancha.site/`;
   - política de privacidad: `https://kancha.site/privacidad/`;
   - términos: `https://kancha.site/terminos/`.
3. Enviar la **verificación de marca** (2 o 3 días hábiles) y, cuando la aprueben, **publicar la app** (Audience → *Publish app*). El resultado vale 7 días: publicar dentro de ese plazo.

## Google Play (al crear la ficha)

- Política de privacidad: `https://kancha.site/privacidad/`.
- Seguridad de los datos → eliminación de la cuenta: `https://kancha.site/eliminar-cuenta/`.

## Pedidos de eliminación por correo

Cuando alguien escriba pidiendo eliminar su cuenta, comprobar que escribió desde el correo de la cuenta y, en el servidor,
desde `back-reservas` con el venv activo:

```
python -m scripts.eliminar_cuenta correo@gmail.com
```

Muestra la cuenta y lo que va a pasar, y pide escribir `ELIMINAR`. Luego responder el correo para confirmarlo.
Plazo comprometido en la página: 10 días hábiles.

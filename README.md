# Talento Pets — Autenticador

## Publicar en GitHub Pages
1. Crea un repositorio en GitHub (por ejemplo: `talento-pets-autenticador`).
2. Sube `index.html`, `README.md` y la carpeta `assets`.
3. En el repositorio entra a **Settings → Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**.
5. Elige `main` y `/ (root)`, guarda y espera a que GitHub genere el enlace público.

## Fotografías
Copia las fotografías JPG cuadradas dentro de `assets/` usando exactamente estos nombres:
- `Tale.JPG`
- `Humi.JPG`
- `Sele.JPG`
- `Capi.JPG`
- `Reclu.JPG`
- `Nomi.JPG`
- `stitch.JPG`

La página muestra un recuadro de fotografía si todavía no existe el archivo correspondiente. Recomendación: imágenes cuadradas 1:1.

## Códigos reconocidos
- `TALE-12/2026`
- `HUMI-12/2026`
- `SELE-12/2026`
- `CAPI-12/2026`
- `RECLU-12/2026`
- `NORMI-12/2026`
- `STITCH-12/2026`

## Nota importante sobre autenticidad
Esta versión funciona como demostración estática: valida los códigos definidos dentro del JavaScript del navegador. Es útil para una colección privada o dinámica de presentación, pero no es una autenticación antifraude: los códigos y la lógica pueden inspeccionarse desde el navegador. Para una verificación oficial resistente a falsificaciones, conviene conectar una base de datos y un servicio de validación del lado del servidor, además de emitir códigos únicos por unidad.

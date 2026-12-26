# Feliz Navidad · Josué Acuña

Postal navideña animada, creada con HTML, CSS y JavaScript (Canvas 2D). Funciona sin bibliotecas externas, sin servidor propio y sin conexión una vez descargada. Se adapta a teléfonos, tabletas y monitores de hasta 4K UHD; usa la resolución física disponible y limita la carga gráfica para proteger el rendimiento. No contiene audio.

## Probar

Abre `index.html` directamente con Firefox, Chrome o Edge. También puedes usar la extensión Live Server de VS Code. No hay que instalar Python, Node.js ni dependencias.

## Publicar en GitHub Pages (recomendado)

1. Crea un repositorio público en https://github.com/new con el nombre `navidad`.
2. Descomprime este ZIP. Sube **el contenido** a la raíz del repositorio: `index.html`, `portada.jpg`, `README.md` y la carpeta oculta `.github`.
3. En el repositorio entra a **Settings → Pages → Build and deployment → Source** y selecciona **GitHub Actions**.
4. En la pestaña **Actions**, selecciona **Publicar saludo navideño → Run workflow** (rama main). El flujo ajusta automáticamente las direcciones absolutas de la miniatura y la página.
5. Cuando termine, abre el enlace de publicación en Settings → Pages. Será parecido a `https://TU-USUARIO.github.io/navidad/` (tu usuario y nombre de repositorio reales).

Si GitHub no muestra la acción, comprueba que el archivo `.github/workflows/pages.yml` esté en la rama main.

### Subir con Git desde Ubuntu (opcional)

Dentro de la carpeta descomprimida:

```bash
git init -b main
git add .
git commit -m "Postal de Navidad"
git remote add origin https://github.com/TU-USUARIO/navidad.git
git push -u origin main
```

Primero crea el repositorio vacío y sustituye TU-USUARIO por tu usuario. Autentícate si GitHub lo solicita.

### Alternativa sin GitHub Actions

Si prefieres subir únicamente `index.html` y `portada.jpg`, antes de subirlos reemplaza todas las apariciones de `https://TU-USUARIO.github.io/navidad` en index.html por la URL real de tu sitio (sin la barra final). En Settings → Pages, elige Deploy from a branch → main → /(root) → Save.

## WhatsApp

La página incluye metadatos Open Graph y una imagen JPG de 1200 × 630. Cuando el sitio esté publicado, pega el enlace público HTTPS en un chat y espera a que se cargue la vista previa antes de enviarlo. WhatsApp puede mostrar la imagen, el título y la descripción, según la versión, configuración y caché de la aplicación. No se puede garantizar que la miniatura aparezca, ni ejecutar el JavaScript de la página dentro del chat. La animación se reproduce cuando el destinatario abre el enlace.

## Personalizar

Todo el arte y la animación está dentro de index.html. No hay recursos externos, rastreadores, formularios ni permisos solicitados. Si cambias el saludo o el diseño, también reemplaza la portada social para que coincida.

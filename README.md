# YKS GAMES — Ritmo de Calle (Android / PWA)

Esta edición añade:
- Manifest e iconos para instalar desde Chrome Android.
- Service worker para cachear la estructura principal.
- Controles táctiles de flechas para jugar desde celular.
- Las diez pistas aportadas, limitadas a 2:00 cada una.

## Publicar desde tu Android sin computadora
1. Descarga y descomprime este ZIP en tu teléfono (usa el administrador de archivos).
2. En Chrome entra a https://github.com y crea una cuenta o inicia sesión.
3. Crea un repositorio público llamado `yks-games`.
4. En el repositorio usa Add file > Upload files y sube el contenido de esta carpeta (no subas la carpeta contenedora como único archivo; `index.html` debe quedar en la raíz del repositorio).
5. Pulsa Commit changes.
6. En Settings > Pages, en Build and deployment elige Deploy from a branch; selecciona `main` y `/(root)`, y guarda.
7. Espera a que GitHub Pages publique el sitio. La dirección tendrá el formato `https://TU-USUARIO.github.io/yks-games/`.
8. Abre esa dirección en Chrome Android, menú ⋮ > Instalar aplicación o Añadir a pantalla de inicio.

IMPORTANTE:
- GitHub Pages hace público el repositorio y el sitio. Las canciones se publicarán para que cualquiera pueda escucharlas. Asegúrate de que tienes derecho a compartirlas públicamente antes de subirlas.
- El juego carga Three.js desde un CDN, por lo que la primera carga y el render 3D necesitan internet. El service worker guarda parte de la interfaz, pero no convierte todavía todo el juego en una experiencia 100% offline.
- Esto instala una PWA desde Chrome; todavía no es un APK independiente ni una publicación en Google Play.
- Este proyecto es un prototipo. No es todavía un juego AAA terminado ni ha pasado pruebas completas en distintos teléfonos.

## Documentación
- GitHub Pages: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
- Instalar web apps en Android: https://support.google.com/chrome/answer/9658361?co=GENIE.Platform%3DAndroid

# Mi ritmo
Aplicación web progresiva (PWA), sin dependencias, cuentas ni base de datos remota.

## Probar en VS Code
1. Abre la carpeta descomprimida con File > Open Folder.
2. Abre Terminal > New Terminal y ejecuta `python -m http.server 8000` (en Windows también puedes usar `py -m http.server 8000`).
3. Visita http://localhost:8000 en tu navegador. También puedes usar la extensión Live Server.

## Usar desde el teléfono
Publica el contenido de la carpeta en un alojamiento estático HTTPS, por ejemplo GitHub Pages. Crea un repositorio, sube los archivos en su raíz y en Settings > Pages selecciona Deploy from a branch, main, / (root). Abre la URL publicada que GitHub muestra en Pages. En iPhone, Safari > Compartir > Añadir a pantalla de inicio. En Android, Chrome > menú > Instalar aplicación o Añadir a pantalla de inicio (según navegador). Abre una vez con internet para que se guarden los archivos para uso sin conexión.

## Datos
Cada fecha tiene sus propios registros. Los cambios se guardan en localStorage del navegador, no en GitHub. Exporta periódicamente una copia JSON desde Ajustes; puedes importarla en otro dispositivo. No existe sincronización automática. Borrar datos del sitio puede borrar el historial. Los objetivos actuales se aplican al cálculo histórico. La semana usa lunes a domingo, excluye fechas futuras y el trabajo de fin de semana. Escribir se registra únicamente como casilla; el contenido queda en tu cuaderno.

## Archivos
- index.html: estructura y estilos.
- app.js: interacción y almacenamiento.
- manifest.webmanifest y sw.js: instalación y uso sin conexión.
- icon-*.png: iconos.

Se verificó la sintaxis JavaScript con Node; no se ha comprobado en un teléfono real.

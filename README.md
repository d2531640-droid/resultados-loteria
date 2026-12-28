# Balotas: resultados de lotería

Página didáctica, estática y en español para crear resultados de lotería con seis balotas. Puedes editar los textos, los números (del 0 al 99) y el color de cada balota (rojo, amarillo o azul).

## Compartir un resultado

Pulsa **Compartir resultado**. La página muestra un enlace listo para copiar, además de ofrecer el menú nativo de compartir cuando está disponible. Cada enlace muestra una copia del resultado y se puede abrir sin iniciar sesión. Quien recibe el enlace puede pulsar **Editar una copia** para personalizar y compartir sus propios cambios. Cada enlace conserva la copia que se creó en ese momento; el modo edición guarda los cambios en el navegador donde se hicieron.

No compartas el archivo `index.html` descargado ni un enlace que empiece con `file://`: solo existe en tu computadora. Abre la dirección publicada con `https://` antes de compartir el resultado.

## Publicación

La primera vez, entra en **Settings → Pages** y selecciona **GitHub Actions** como origen de publicación. GitHub requiere habilitar Pages desde la configuración del repositorio; después de ese paso, el flujo de trabajo en `.github/workflows/pages.yml` publica el sitio automáticamente al subir cambios a `main`.

Para volver a publicar manualmente, abre la pestaña **Actions**, selecciona **Publicar sitio en GitHub Pages** y pulsa **Run workflow**. La dirección del sitio será `https://d2531640-droid.github.io/resultados-loteria/`.

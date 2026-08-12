# Plan Ramiro

App web para seguir el plan de comidas y el entrenamiento de rugby. Todo el registro
se guarda en el propio iPhone, no viaja a ningún servidor.

## Publicarla en GitHub Pages

1. Entrá a [github.com](https://github.com) y creá una cuenta si no tenés.
2. Botón **New repository**. Nombre: `plan`. Marcá **Public** y creá el repositorio.
3. En el repositorio vacío, tocá **uploading an existing file** y subí los cuatro
   archivos: `index.html`, `manifest.json`, `sw.js`, `icon.png`. Confirmá con **Commit changes**.
4. Pestaña **Settings** → **Pages** (menú de la izquierda).
5. En *Branch* elegí `main`, carpeta `/ (root)`, y guardá.
6. Esperá un minuto y recargá la página. Ahí aparece la dirección, del estilo
   `https://TUUSUARIO.github.io/plan/`.

## Instalarla en el iPhone

1. Abrí esa dirección **en Safari** (no en Chrome: la instalación solo funciona en Safari).
2. Botón de compartir → **Agregar a inicio**.
3. Queda con ícono propio y abre a pantalla completa, sin barra del navegador.

Después de la primera visita funciona sin señal, así que sirve en un gimnasio sin datos.

## Actualizarla

Editá `index.html` en GitHub y guardá los cambios. En el iPhone, cerrá la app por completo
y volvé a abrirla dos veces: la primera baja la versión nueva, la segunda la muestra.

## El ciclo de 4 semanas

La app calcula sola en qué semana del ciclo estás, contando desde un lunes de arranque.
Si querés moverlo, entrá a **Registro → Reiniciar ciclo** y poné la fecha del lunes que
corresponda.

## Los datos

Se guardan en el almacenamiento local de Safari. Si borrás el historial o pasás varias
semanas sin abrir la app, iOS los puede limpiar. En **Registro → Bajar copia** obtenés un
archivo `.json` que después restaurás desde el mismo lugar. Vale la pena hacerlo una vez
por mes, cuando cerrás el ciclo.

# Plan Ramiro

App web para seguir el plan de comidas y el entrenamiento de rugby. Todo el registro
se guarda en el propio iPhone, no viaja a ningún servidor.

## Cómo se entrena con ella

Cada serie se anota por separado, con su **peso**, sus **repeticiones** y, si querés,
el **RIR** (cuántas repeticiones te quedaron en el tanque). Podés cambiar el peso
entre serie y serie: lo que queda guardado es lo que hiciste de verdad, no lo que
estaba planeado.

Con eso la app estima tu máximo con la fórmula de Epley y de ahí saca el peso
objetivo de cada ejercicio, ajustado al RIR que corresponde a la semana del ciclo
(3 en la semana 1, 2 en la 2, 1 en la 3, y 3 otra vez en la descarga). No hace falta
que vayas a buscar un máximo real: alcanza con entrenar y anotar.

El objetivo del día se calcula con el historial **hasta ayer**, así no se mueve
mientras estás en el medio de la sesión.

Al registrar una serie arranca solo el temporizador de descanso: 3 minutos en los
compuestos de fuerza, 2 en potencia, 90 segundos en hipertrofia y 1 minuto en los
preventivos. Mientras estás en la pantalla de entrenamiento la pantalla no se apaga,
para no tener que desbloquear el teléfono entre series. Las dos cosas se apagan desde
**Registro → Ajustes**.

## Revisión de micronutrientes (diciembre 2026)

El plan de comidas se revisó nutriente por nutriente. Trece de quince vitaminas y
minerales ya estaban cubiertos. Para cerrar los dos que faltaban cambiaron ocho comidas:
dos por semana pasaron de pescado blanco (merluza, atún al natural) a pescado azul
(caballa, sardinas, trucha o salmón). Eso resuelve el omega-3 y el calcio, y sube la
vitamina D de 39 % a 67 % de lo recomendado.

La vitamina D no se cierra del todo con comida a esta latitud. Lo que corresponde es un
análisis de 25-hidroxivitamina D, de preferencia al final del invierno, y que la
nutricionista decida si hace falta suplementar.

Se sumaron además 1 cucharada diaria de semillas (girasol y sésamo) y una nota en la
lista de compras: la sal tiene que ser fina yodada, no rosada ni marina.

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

Cualquier día podés hacer otra rutina: **Plan → la rutina que quieras → Hacer esta hoy**.
Sirve para los días que no son de gimnasio o cuando querés cambiar el orden de la semana.

## Los datos

Se guardan en el almacenamiento local de Safari. Si borrás el historial o pasás varias
semanas sin abrir la app, iOS los puede limpiar. En **Registro → Bajar copia** obtenés un
archivo `.json` que después restaurás desde el mismo lugar. Vale la pena hacerlo una vez
por mes, cuando cerrás el ciclo.

Las versiones viejas de la app guardaban una sola carga por ejercicio. Esos registros se
convierten solos al formato nuevo: las series quedan con su peso, y sin repeticiones,
porque en ese momento no se anotaban. Por eso no generan un máximo estimado.

## De dónde salen algunas ideas

El modelo de registro por serie, el máximo estimado con tope de 12 repeticiones, el
temporizador contra reloj de pared y el bloqueo de pantalla están inspirados en
[openGym](https://github.com/rcnsh/opengym), un entrenador autoalojado de código abierto.
El código acá es propio: openGym es AGPL-3.0 y copiarlo obligaría a licenciar este
repositorio igual.

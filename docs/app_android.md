# App Android «Visor HILAM» (PWA + Google Play)

El mismo visor `…_LF_NN.html` sirve en los tres casos. Cambia solo dónde se abre:

| Flujo | Cómo se abre | Planos, 3D, anotaciones | Cámara: realidad aumentada y QR |
|---|---|---|---|
| 1. PC | doble clic en el `.html` (Edge / Chrome) | sí | oculta |
| 2. Teléfono, Chrome | el `.html` descargado, abierto con Chrome | sí | oculta |
| 3. App «Visor HILAM» (Android) | «Compartir → Visor HILAM», o «Abrir visor» dentro de la app | sí | **visible** |

**Cómo lo sabe el visor:** la app agrega `window.HILAM_APP` (y `LF_APP`, para Láminas) a la página antes de mostrarla. Sin esa marca, el botón
el botón Cámara no aparece. No se mira el navegador ni el equipo: así el mismo archivo se comporta igual en todo PC y teléfono.
Dentro de la app la página corre en el origen https de la app, que es lo que exige el navegador para dar la cámara y la realidad aumentada (WebXR; el marco del visor lleva `allow="camera; xr-spatial-tracking"`).

## Una app para todos los visores de la suite
«Visor HILAM» no es la app de Láminas: abre los visores `.html` de toda la suite y los ordena por **proyecto**.

**Cómo reconoce cada visor** (en este orden):
1. la marca `<meta name="hilam-visor" content="laminas|control|comentarios|montaje|carga|avance">`;
2. el nombre del archivo de la suite: `<código>_LF_NN` Láminas, `_RC_` Reporte de Control, `_CC_` Control de
   comentarios, `<código>_VC_E1-5_vNN` Carga 3D;
3. el título: «Láminas de fabricación», «Reporte de Control», «… comentarios», «Visor de montaje» / armado,
   «Avance de obra», «… carga en 3D»;
4. cualquier `.html` que diga HILAM queda como «Visor HILAM».

Probado con Láminas, un informe de Reporte de Control (1,2 MB), un visor de Estudio de montaje y la plantilla de Avance
de obra: todos abren dentro de la app. Un `.html` que no es de la suite se puede abrir igual, pero **aislado** (sandbox):
sin cámara y sin acceso a los visores y revisiones guardados.

**Proyecto:** `<meta name="hilam-proyecto" content="2645 · nombre">` (Láminas lo lleva desde v0.12) o, si no está, los
datos de Láminas, el código al inicio del nombre del archivo o lo que sigue a « · » en el título. Estudio de montaje y
Avance de obra no traen el proyecto: quedan en «Sin proyecto» y se mueven con **⇄** al que corresponda. **Recomendado
para las otras apps:** agregar en el `<head>` de sus visores exportados:

```html
<meta name="hilam-visor" content="montaje">
<meta name="hilam-proyecto" content="2645 · Edificio Copec">
<meta name="hilam-fecha" content="2026-11-21">
```

A cada visor la app le agrega `window.HILAM_APP = {version, platform: "pwa"}` (y `LF_APP`, para Láminas): si existe, el
visor sabe que corre en la app y puede ofrecer lo que necesita https o permisos (la cámara, la revisión en terreno).
Un visor que depende de su servidor local (p. ej. el escenario de Truck Optimizer) no funciona en el teléfono.

## Carga 3D y Avance de obra (Truck Optimizer)
Los dos llevan las mismas marcas que Láminas (`hilam-visor`, `hilam-proyecto`, `hilam-fecha`, `hilam-version`,
`hilam-clave`), con el proyecto como `<código> · <carpeta del modelo>` sacado de la estructura HILAM: así entran al mismo
proyecto que sus láminas, informes y comentarios.

- **Carga 3D:** `informes\<código>_VC_E<envíos>_v<NN>.html`, p. ej. `2645_VC_E1-5_v02.html`. Envíos abreviados
  (`E3`, `E1-5`, `E1-3+7`, `E1-20x8`); la versión sube por conjunto de envíos y nunca se pisa un archivo.
- **Avance de obra:** `<CORTO>_vNN.html` (como antes), ahora con las marcas.
- **«Anterior»:** dentro de un proyecto, de cada visor con clave (`carga|E1-5`, `avance|TW`) la versión más alta es la
  vigente. Las anteriores salen atenuadas con la etiqueta «anterior», y abrirlas pide confirmación («hay una versión más
  nueva»). Conjuntos de envíos distintos (E1-5 y E1-6) no se comparan entre sí.
- **Archivos antiguos sin marca** (`envios_1-2-3-4-5_carga_3D.html`, `TW_v01.html`): se reconocen por el título y quedan
  en «Sin proyecto»; se mueven con ⇄ y esa elección no se vuelve a tocar. Al subir las reglas de reconocimiento
  (`RV` en `pwa/index.html`) lo ya guardado se lee de nuevo, salvo lo movido a mano.

## Proyectos, visores y revisiones
- **Inicio:** «Abrir visor» y «Escanear QR» arriba; luego los **proyectos** (código, tipos de visor, visores, revisiones
  y cuántas están observadas), con totales y un buscador cuando hay 4 o más. Al final, plegado: **Ayuda** (guía paso a
  paso, instructivo PDF para descargar o enviar, cómo abrir un visor, QR y cámara) y **Respaldo**.
- **Proyecto:** un resumen de revisiones (conformes: solo con ese resultado marcado; observadas: no conforme, retrabajo o,
  sin resultado, algún ✗ o incidencia; el resto, sin resultado) y sus **visores** (tipo, fecha de exportación, tamaño; abrir, ⇄ mover a otro proyecto, ✕ eliminar) y sus
  **revisiones en terreno** (pieza, ✓ / ✗, fecha, observación; tocarla abre el visor en esa pieza). «Eliminar
  proyecto» borra sus visores y revisiones del teléfono.
- **Revisiones:** se hacen en la ficha de la pieza dentro del visor y se guardan por proyecto y pieza. Siguen ahí al
  abrir una exportación nueva del mismo proyecto. Quedan solo en ese teléfono.
- **Almacenamiento persistente:** la app lo pide al abrir (`navigator.storage.persist`). Con la app instalada, Chrome
  normalmente lo concede y Android ya no borra los datos aunque falte espacio; el inicio lo muestra (verde: protegido).
- **Atrás de Android:** cierra la realidad aumentada, luego el visor, luego el proyecto. En Android no hay botón «←» propio.
- **Volver en iPhone / iPad:** no tienen botón del sistema, así que la app muestra sobre el visor una barra «‹ Volver»
  (solo en esos equipos). Sirve para todos los visores, también los ya exportados: no hay que volver a exportar.

## Qué hay en el repositorio

```
pwa/                         la app web (se publica tal cual)
  index.html                 inicio: proyectos con sus visores y revisiones; muestra el visor a pantalla completa
  sw.js                      sin conexión + recibe los archivos compartidos (Web Share Target)
  manifest.webmanifest       nombre, íconos, share_target (.html), file_handlers
  privacidad.html            política de privacidad (Play la pide)
  guia.html                  guía animada: instalar, abrir y enviar visores (Android y iPhone)
  Instructivo_Visor_HILAM.pdf  los mismos pasos en 3 hojas carta; se rehace con python tools/armar_instructivo.py
  icons/                     192, 512 y «maskable» 512 (python tools/make_icon.py)
  .well-known/assetlinks.json  vínculo dominio ↔ app de Play (hay que poner la huella SHA-256)
android/twa-manifest.json    configuración de la app Android (Trusted Web Activity, con Bubblewrap)
.github/workflows/pwa-pages.yml   publica pwa/ en GitHub Pages al hacer push a main
.github/workflows/android-aab.yml compila el .aab firmado (a mano, desde Actions)
```

**Privacidad:** los visores `.html` de los proyectos **no se suben a GitHub ni a ningún servidor**. Solo se publica la
app vacía. Cada visor queda en el teléfono que lo abrió (almacenamiento de la app, dentro de su proyecto).

## Cómo funciona la app
- Es una **PWA** (página web instalable) empaquetada como app de Android con **Trusted Web Activity (TWA)**. La app de
  Play abre la PWA en Chrome a pantalla completa, sin barra de dirección. No hay código Java/Kotlin propio: el proyecto
  Android lo genera Bubblewrap (herramienta oficial de Google) a partir de `android/twa-manifest.json`.
- **Compartir → Visor HILAM:** Android le entrega el archivo a la app (`share_target`). El service worker lo guarda y la
  app lo abre.
- **Abrir visor:** selector de archivos del teléfono.
- **Sin conexión:** la app queda guardada en el teléfono; los visores también.
- **Cámara / realidad aumentada:** la pide Chrome la primera vez (permiso de cámara para la app/sitio). La realidad aumentada
  necesita «Servicios de Google Play para RA» (ARCore) en el teléfono; sin ellos, el visor lo avisa.

## ¿Se compila en GitHub? Sí
1. **`pwa-pages.yml`** publica `pwa/` en GitHub Pages (https) con cada push a `main`.
2. **`android-aab.yml`** (Actions → *Android AAB* → *Run workflow*, con versionCode y versionName) instala JDK 17, el
   SDK de Android y Bubblewrap, genera el proyecto, firma con tu clave de subida y deja como *artifact*
   `app-release-bundle.aab` (para Play) y `app-release-signed.apk` (para instalar a mano y probar).

Ese workflow **no se ha ejecutado todavía**: lo escribí sin acceso a Actions. La primera vez puede necesitar algún
ajuste (rutas o versiones de Bubblewrap). Como respaldo para la primera versión: <https://www.pwabuilder.com> genera
el mismo paquete Android desde la URL de la PWA, sin instalar nada.

## Dominio elegido: `USUARIO.github.io`
La app queda en `https://USUARIO.github.io/`, en un repositorio **aparte** llamado exactamente `USUARIO.github.io`,
que lleva solo la app (`pwa/`, `android/`, workflows y esta guía). Puede ser público (GitHub Pages gratis): no tiene el
plugin ni datos de proyectos. Se arma y se actualiza desde este proyecto:

```
python tools/preparar_repo_app.py USUARIO
```

Crea la carpeta `USUARIO.github.io` junto a `cadwork_DOC`, con `TU-DOMINIO` ya reemplazado, y conserva la huella
SHA-256 de Play que ya esté puesta en su `assetlinks.json`. Ojo: el dominio queda ligado a esa cuenta de GitHub. Si la
app es de la empresa, conviene una **organización** de GitHub (`ORGANIZACION.github.io` funciona igual) y no una
cuenta personal.

### Por qué la raíz del dominio
Para que la app abra **sin barra de dirección**, Android verifica el archivo `/.well-known/assetlinks.json` en la
**raíz del dominio**. Con GitHub Pages hay dos formas:

- **A. Dominio propio** (recomendado), p. ej. `laminas.hilam.cl` apuntando a GitHub Pages de este repositorio
  (*Settings → Pages → Custom domain* + un registro CNAME en el DNS). La app queda en la raíz y se puede cambiar de
  hosting sin cambiar la app.
- **B. Repositorio `USUARIO.github.io`**: la página de usuario/organización sí está en la raíz del dominio.

Un repositorio común (`USUARIO.github.io/laminas/`) **no sirve** para la TWA: el `assetlinks.json` quedaría en
`/laminas/.well-known/`, no en la raíz, y la app mostraría la barra de dirección de Chrome.

`tools/preparar_repo_app.py` reemplaza `TU-DOMINIO` en `android/twa-manifest.json`.

## Pasos
### 1. GitHub
1. Crear en GitHub el repositorio público **`USUARIO.github.io`**, vacío.
2. `python tools/preparar_repo_app.py USUARIO` y, en la carpeta creada: `git init -b main`, `git add .`,
   `git commit -m "App Láminas 1.0.0"`, `git remote add origin https://github.com/USUARIO/USUARIO.github.io.git`,
   `git push -u origin main`.
3. *Settings → Pages → Source: GitHub Actions*. Con el push, `pwa-pages.yml` publica.
4. Abrir `https://TU-DOMINIO/` en Chrome del teléfono: debe verse la app y ofrecer «Instalar app».

### 2. Clave de firma (una vez)
Con el JDK instalado (o el de Android Studio):
```
keytool -genkeypair -v -keystore hilam-upload.keystore -alias hilam -keyalg RSA -keysize 2048 -validity 10000
```
Guárdala fuera del repositorio (está en `.gitignore`), con sus contraseñas. En GitHub → *Settings → Secrets and
variables → Actions* crear:
- `ANDROID_KEYSTORE_BASE64`: el archivo en base64 (PowerShell:
  `[Convert]::ToBase64String([IO.File]::ReadAllBytes("hilam-upload.keystore"))`)
- `ANDROID_KEYSTORE_PASSWORD` y `ANDROID_KEY_PASSWORD`

Es la **clave de subida**. Con *Play App Signing* Google firma la app final con su propia clave; si pierdes la de
subida, se puede reemplazar desde Play Console.

### 3. Compilar
Actions → *Android AAB* → *Run workflow* (versionCode 1, versionName 1.0.0). Descargar el artifact.

### 4. Google Play Console
Ya conoces el flujo general; lo propio de una TWA:
1. **Crear app**: nombre «Visor HILAM», app, gratis. El *package name* es `cl.hilam.visor`
   (`packageId` en `android/twa-manifest.json`): **elígelo antes de la primera subida**, después no se puede cambiar.
2. **Prueba interna** → nueva versión → subir `app-release-bundle.aab`. Aceptar *Play App Signing*.
3. **Huella de firma:** *Integridad de la app → Firma de apps* → copiar **SHA-256 de la clave de firma de apps**.
   Pegarla en `pwa/.well-known/assetlinks.json` (y, si instalas el `.apk` firmado a mano para probar, agregar también
   la SHA-256 de la clave de subida: el workflow la imprime al final). Hacer push: Pages la publica.
   Comprobar en `https://TU-DOMINIO/.well-known/assetlinks.json`.
4. Instalar desde la prueba interna: debe abrir **sin barra de dirección**. Si aparece la barra, la huella o el
   dominio de `assetlinks.json` no calzan.
5. **Ficha de Play:** íconos (`pwa/icons/icon-512.png`), capturas del teléfono, descripción.
6. **Contenido de la app:**
   - Política de privacidad: `https://TU-DOMINIO/privacidad.html` (completa el correo de contacto).
   - Seguridad de los datos: la app **no recopila ni comparte datos** (archivos e imágenes de la cámara se procesan
     en el teléfono).
   - Acceso a la app: sin inicio de sesión.
   - Clasificación de contenido, público objetivo (adultos), anuncios: no.
7. Si tu cuenta de desarrollador es **personal y creada después de noviembre de 2023**, Play exige una prueba
   cerrada con 12 testers por 14 días antes de producción. Las cuentas de organización no tienen ese requisito.
8. **Producción** cuando la prueba interna esté bien.

### Actualizaciones
- **Cambios del visor:** no tocan la app. Los visores nuevos se exportan desde Cadwork como siempre.
- **Cambios de la app web** (`pwa/`): push a `main` y listo. Los teléfonos la actualizan solos, sin pasar por Play.
  Subir el nombre de caché en `pwa/sw.js` (`laminas-vX`) para que se renueve enseguida.
- **Cambios de la parte Android** (nombre, ícono, colores, `twa-manifest.json`): nueva compilación con versionCode
  mayor y subirla a Play.

## Probado y pendiente
Probado en el navegador (Chrome, vista de teléfono, servidor local):
- PC y teléfono abriendo el `.html` directo: planos, 3D y anotaciones funcionan; el botón Cámara no aparece.
- App: recibir por «Compartir» (POST multipart como el de Android), «Recientes», abrir el visor con el botón Cámara visible (realidad aumentada y escanear QR),
  el aviso sin ARCore, «atrás» que cierra primero la realidad aumentada y luego el visor. El modo sin conexión
  está hecho (el service worker guarda la app) pero no lo pude probar cortando la red.

Pendiente (necesita un teléfono y la cuenta de Play):
- El primer `android-aab.yml` en Actions.
- Compartir desde WhatsApp / Teams / Archivos en un Android real. Algunas apps comparten el `.html` como
  `application/octet-stream`; si «Visor HILAM» no aparece en la lista para compartir, hay que ampliar `accept`.
- «Abrir con» desde el administrador de archivos o WhatsApp (`file_handlers`): la PWA instalada desde Chrome **no**
  aparece ahí (probado en un Samsung); sí en «Compartir». La app de Play (TWA) puede registrarse para «Abrir con»
  (`fileHandlers` de Bubblewrap): falta probarlo. Ojo: en «Abrir con» suele aparecer «Visualizador de HTML», el visor
  de Android, que no ejecuta JavaScript: el visor muestra un aviso pidiendo abrirlo con Chrome o con Visor HILAM.
- iPhone: no hay app de App Store. En Safari la PWA se puede «Agregar a inicio», pero no recibe archivos compartidos.

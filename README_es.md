py-redact
=========

*(English: [README.md](README.md))*

py-redact censura documentos PDF. Se marca en las páginas lo que debe
desaparecer (un nombre, un número de teléfono, un encabezado que se repite
en todas las páginas, una imagen), y en la copia censurada se elimina para
siempre lo que hay debajo de cada recuadro: el texto, la parte de las
imágenes que queda debajo, los dibujos que cubre y las anotaciones y campos
de formulario que toca. El lugar se rellena luego con el color que se
elija, también blanco, o se deja como está, y encima puede escribirse un
texto, como `CENSURADO` o un código de las excepciones de la FOIA
estadounidense.

No es lo mismo que dibujar un rectángulo negro sobre el texto. El
rectángulo lo oculta a la vista, pero el texto sigue en el archivo, y
cualquiera puede seleccionarlo, copiarlo o buscarlo. py-redact lo saca del
archivo y, al guardar, revisa la copia para asegurarse de que nada de lo que
estaba debajo de un recuadro pueda leerse todavía.

Tiene una ventana, en español y en inglés, y funciona en Linux, Windows y
macOS. Se arrastra
sobre un texto para marcarlo, o en otra parte para dibujar un recuadro; se buscan y
marcan todos los lugares donde aparece una palabra, una lista de palabras o
un patrón (números de teléfono, direcciones de correo, números de tarjeta,
fechas, números de identidad, cuentas bancarias); un recuadro se repite en
otras páginas, y se quita la información oculta de un documento
(metadatos, adjuntos, marcadores, comentarios, texto oculto, scripts). La
copia censurada también puede guardarse como PDF/A o PDF/X.

Soy Nicolas Vaughan (<nicolasvaughan@proton.me>), y lo escribí en 2026. Es
software libre, bajo la Licencia Pública General de GNU, versión 3 o
posterior (véase "Licencia").

[Nicolas Vaughan](https://artehum.uniandes.edu.co/profesores/nicolas-vaughan/)
es profesor asociado de Literatura en la Facultad de Artes y Humanidades de
la Universidad de los Andes, Bogotá, Colombia.

Capturas de pantalla
--------------------

Una carta con tres clases de recuadros: el encabezado, que va en todas las
páginas (contorno discontinuo), el nombre, con un código escrito encima
(seleccionado, en azul), y el teléfono y la dirección de correo que encontró
la búsqueda de patrones:

![La ventana](docs/img/window_es.png)

Buscar y censurar, con patrones:

![Buscar y censurar](docs/img/find_es.png)

Las propiedades de un recuadro:

![Las propiedades de un recuadro](docs/img/properties_es.png)

Estas seis imágenes (tres en cada idioma) las hace `uv run python
tools/screenshots.py`, que dibuja la ventana fuera de la vista, sobre una
carta que escribe cada vez con nombres y números inventados, y las guarda en
`docs/img/`.

Instalación
-----------

### Qué se necesita

* **Linux**: la AppImage no necesita nada más: trae su propio Python, Qt y
  PyMuPDF, y funciona con glibc 2.34 o posterior (Ubuntu 22.04, Debian 12,
  Fedora 35 y posteriores). El paquete de Fedora necesita Fedora 44 o
  posterior, y usa el Python, el PyMuPDF y el PySide6 de Fedora.
* **Windows y macOS** (y Linux, si se prefiere): Python 3.14 o posterior.
  El instalador del código fuente (véase "Con los instaladores") instala
  PyMuPDF y PySide6 solo para py-redact; no hay binarios que descargar.
* **Desde el código fuente**, a mano: Python 3.14 o posterior y
  [uv](https://docs.astral.sh/uv/), que trae lo demás.

Para guardar PDF/A o PDF/X, cualquiera de ellos necesita
[pdf2iso](https://github.com/nivaca/pdf2iso) (véase "PDF/A y PDF/X").

### Conseguir el programa

Cada versión está en las
[versiones publicadas](https://github.com/nivaca/py-redact/releases) de
GitHub, con estos archivos:

    py-redact-VERSIÓN.zip                 el código fuente, en un zip, con los instaladores
    py-redact-VERSIÓN-x86_64.AppImage     la AppImage (Linux)
    py-redact-VERSIÓN-1.fc45.noarch.rpm   el paquete de Fedora, firmado
    py_redact-VERSIÓN.tar.gz              el paquete fuente, para Python
    py_redact-VERSIÓN-py3-none-any.whl    la rueda (wheel), para Python
    ARCHIVO.asc                           la firma de cada archivo
    SHA256SUMS, SHA256SUMS.asc            las sumas de comprobación, y su firma
    RPM-GPG-KEY-py-redact                 la clave que los firma todos

Cada archivo, y la etiqueta de la versión, se firman con la misma clave.
Para comprobar una descarga, se importa la clave una vez y luego se
comprueban la firma del archivo y su suma:

    $ gpg --import RPM-GPG-KEY-py-redact
    $ gpg --verify py-redact-VERSIÓN.zip.asc py-redact-VERSIÓN.zip
    $ gpg --verify SHA256SUMS.asc SHA256SUMS && sha256sum -c --ignore-missing SHA256SUMS

El RPM lleva además su firma dentro: después de `sudo rpm --import
RPM-GPG-KEY-py-redact` (véase "Fedora (Copr)"), `rpm -K` la comprueba. La
etiqueta puede comprobarse en un clon con `git tag -v vVERSIÓN`.

El código fuente también puede clonarse:

    $ git clone https://github.com/nivaca/py-redact.git

### Con los instaladores (Windows, macOS, Linux)

La carpeta `install/` del código trae un instalador para cada sistema. Cada
uno crea un entorno de Python propio para py-redact, instala en él
py-redact con PyMuPDF y PySide6 (descargados de PyPI, así que la primera vez
necesita internet y unos minutos) y lo añade al menú del sistema. No se
compila nada, no hacen falta permisos de administrador y la configuración
no se toca. Primero se instala Python 3.14 o posterior, si no está; luego
se descarga `py-redact-VERSIÓN.zip` y se descomprime (o se clona el código).
Los tres instaladores se corren en máquinas de GitHub (el de Linux con cada
cambio del programa, los de Windows y macOS cuando se inician a mano), que
luego corren las pruebas sobre el
programa instalado, lo abren en la pantalla para censurar un documento y
guardan imágenes de ello (`.github/smoke.py`), y lo desinstalan
(`.github/workflows/installers.yml`).

**Windows.** Python se descarga de
[python.org](https://www.python.org/downloads/windows/). Luego se hace doble
clic en `install\install.bat`, dentro de la carpeta descomprimida, o se
ejecuta desde una consola:

    > install\install.bat              instalar, o actualizar
    > install\install.bat -Desktop     también un acceso directo en el escritorio
    > install\install.bat -Python C:\ruta\a\python.exe
    > install\install.bat -Uninstall

Busca Python con el lanzador `py` (`py -3.14` y posteriores) y como
`python`. Instala py-redact en `%LOCALAPPDATA%\py-redact\venv` y añade
*py-redact* al menú Inicio. Desde una consola, el programa es
`%LOCALAPPDATA%\py-redact\venv\Scripts\py-redact.exe [archivo.pdf]`.
(`install.bat` solo ejecuta `install.ps1` con PowerShell, permitiendo que
corra ese script.)

**macOS.** Python se descarga de
[python.org](https://www.python.org/downloads/macos/) o se instala con
Homebrew (`brew install python@3.14`). Luego, en la Terminal, dentro de la
carpeta descomprimida:

    $ install/install.sh                 instalar, o actualizar
    $ install/install.sh --python /ruta/a/python3.14
    $ install/install.sh --uninstall

Instala py-redact en `~/Library/Application Support/py-redact/venv` y crea
`~/Applications/py-redact.app`, que lo abre desde el Finder, el Launchpad o
Spotlight. La aplicación es un script pequeño que ejecuta ese Python, no un
binario. (Si el zip se descomprimió sin el permiso para ejecutar el
instalador, `bash install/install.sh` lo ejecuta igual.)

**Linux.** El mismo `install/install.sh`. Instala py-redact en
`~/.local/share/py-redact/venv`, con una entrada en el menú (que también se
ofrece para abrir archivos PDF) y sus iconos. Debian y Ubuntu necesitan el
módulo `venv` de su Python como paquete aparte (`python3.14-venv`).

En macOS y en Linux, la orden `py-redact` se enlaza en `~/bin`, si esa
carpeta existe, o si no en `~/.local/bin`. Los instaladores buscan
`python3.14` y posteriores, y `python3`, y usan el primero que sea 3.14 o
posterior; `--python` (o `-Python`) indica otro. En macOS y en Linux,
`install.sh` solo hace esa búsqueda, y luego ejecuta con ese Python
`install/install.py`, que hace lo demás; `install.py` también puede
ejecutarse solo con un Python 3.14 o posterior.

### Una AppImage (cualquier Linux)

Se descarga `py-redact-VERSIÓN-x86_64.AppImage`, se hace ejecutable y se
abre:

    $ chmod +x py-redact-*-x86_64.AppImage
    $ ./py-redact-*-x86_64.AppImage [archivo.pdf]
    $ ./py-redact-*-x86_64.AppImage --version

Programas como AppImageLauncher o Gear Lever la añaden al menú de
aplicaciones.

### Fedora (Copr)

    $ sudo dnf copr enable nivaca/py-redact
    $ sudo dnf install py-redact

Instala `py-redact`, una entrada en el menú (que también se ofrece para
abrir archivos PDF), sus iconos y estos documentos, con el Python, el
PyMuPDF y el PySide6 de Fedora. Los paquetes los construye y firma
[Copr](https://copr.fedorainfracloud.org/coprs/nivaca/py-redact/), para
Fedora 44, 45 y Rawhide.

Cada versión publicada trae además el RPM. Está firmado con la clave del
autor, `RPM-GPG-KEY-py-redact`, que va adjunta a cada versión y está también
en el repositorio ([`packaging/RPM-GPG-KEY-py-redact`](packaging/RPM-GPG-KEY-py-redact)).
Su huella es `8187 0643 CA22 1AF9 0C30 554E BE68 32CD 3599 4948`:

    $ sudo rpm --import RPM-GPG-KEY-py-redact
    $ sudo dnf install ./py-redact-*.noarch.rpm

### Desde el código fuente, con uv

En la carpeta del código (clonado, o el zip descomprimido):

    $ uv sync
    $ uv run py-redact [archivo.pdf]

El primer `uv sync` crea un entorno virtual en `.venv` e instala en él
PyMuPDF y PySide6; no se instala nada en otra parte. Para tener la orden
`py-redact` en cualquier lugar, se instala como herramienta de uv, que la
pone en `~/.local/bin`:

    $ uv tool install .

### Una entrada en el menú

Los instaladores, la AppImage (con AppImageLauncher o Gear Lever) y el
paquete de Fedora tienen la suya. Para la herramienta de uv en Linux, se
copian la entrada y los
iconos a la carpeta de aplicaciones del usuario:

    $ install -Dm644 packaging/py-redact.desktop ~/.local/share/applications/py-redact.desktop
    $ cp -r src/py_redact/icons/linux/hicolor ~/.local/share/icons/

La entrada ejecuta `py-redact`, así que `~/.local/bin` tiene que estar en el
PATH de la sesión de escritorio (suele estarlo). También se ofrece para
abrir archivos PDF.

### PDF/A y PDF/X

Para guardar la copia censurada como PDF/A o PDF/X, py-redact usa otro
programa mío, [pdf2iso](https://github.com/nivaca/pdf2iso)
(necesita Ghostscript). py-redact lo busca, como `pdf2iso` o
`pdf2iso.py`, en el PATH y en `~/bin` y `~/.local/bin` (o, si es anterior a su versión 2.0, como `py-pdfconform` o `py-pdfconform.py`); un programa
abierto desde el menú del escritorio a menudo no tiene esas dos carpetas en
su PATH. Si está en otra parte, se indica su ruta en *Configuración ▸
Configuración… ▸ pdf2iso*, que dice cuál se usará. Un script que no
puede ejecutarse por sí mismo se ejecuta con `python3`. Sin él, esas
opciones aparecen desactivadas y todo lo demás funciona.

### Actualizar

El paquete de Fedora se actualiza con el resto del sistema, `sudo dnf
upgrade`. La AppImage se reemplaza por la nueva. Con los instaladores, se
descomprime el zip nuevo (o `git pull`) y se ejecuta otra vez el
instalador, que rehace el entorno. Desde el código, `git pull`
(o el zip nuevo) y luego `uv sync`, o `uv tool install --reinstall .` para la
herramienta de uv. La configuración y los códigos de censura se conservan.

### Desinstalar

    $ sudo dnf remove py-redact                  # el paquete de Fedora
    $ sudo dnf copr disable nivaca/py-redact     # y su repositorio
    $ uv tool uninstall py-redact                # la herramienta de uv
    $ install/install.sh --uninstall             # el instalador (Linux, macOS)
    > install\install.bat -Uninstall             # el instalador (Windows)

La AppImage, o la carpeta del código, simplemente se borra, igual que la
entrada del menú y los iconos copiados a mano
(`~/.local/share/applications/py-redact.desktop`,
`~/.local/share/icons/hicolor/*/apps/py-redact.*`). La configuración y los
códigos de censura quedan en `~/.config/py-redact/` (véase "Configuración y
archivos"), y pueden borrarse también si no se quieren.

Qué hay dónde
-------------

    install/                los instaladores: install.sh, que ejecuta install.py
                            (Linux, macOS), install.bat e install.ps1 (Windows)
    src/py_redact/          el programa (véase "Cómo funciona")
      locale/es.xml         el español de la ventana
      icons/                su icono, en todos los tamaños, y los de la barra
                            (source/: el dibujo más simple de los tamaños pequeños)
    tests/                  las pruebas (véase "Pruebas")
    docs/                   DESCRIPTION.md y DESCRIPCIÓN_es.md: cómo se hizo;
                            SOFTWARE.md y SOFTWARE_es.md: el software que
                            usa, con sus licencias; img/: las capturas de
                            este README
    packaging/              el paquete de Fedora: su spec, build-rpm.sh, la
                            entrada del menú, la clave pública, RELEASING.md
    tools/                  scripts para hacer la AppImage, las capturas y
                            las versiones publicadas
    pyproject.toml          el proyecto de Python: versión, dependencias
    uv.lock                 las versiones exactas de las dependencias

Cada paquete lo hace una orden:

    $ uv build --out-dir build/release           # la rueda y el paquete fuente, en build/release/
    $ uv run python tools/bundle-appimage.py     # la AppImage, en build/release/
    $ packaging/build-rpm.sh [--sign]            # el RPM, en build/rpm/ (y una copia en dist/)
    $ uv run python tools/screenshots.py         # las capturas, en docs/img/
    $ uv run python tools/icons.py               # los iconos PNG, desde los SVG (Inkscape)

`tools/bundle-appimage.py` descarga, la primera vez, un Python hecho para
AppImages ([python-appimage](https://github.com/niess/python-appimage)) y
[appimagetool](https://github.com/AppImage/appimagetool), instala py-redact
en ese Python, con PyMuPDF y PySide6 en las versiones de `uv.lock` (aquellas
con las que corrieron las pruebas), hace con él una censura para asegurarse
de que funciona y escribe la AppImage. `packaging/build-rpm.sh` construye el RPM con el Python
y los paquetes de Fedora, corriendo todas las pruebas; `--sign` lo firma.
`tools/release.py` hace todo eso y publica una versión en GitHub y
Copr; `packaging/RELEASING.md` cuenta cómo.

Uso
---

Se abre un PDF con *Archivo ▸ Abrir* (Ctrl+O), soltándolo sobre la ventana
o dándolo en la línea de comandos, `py-redact archivo.pdf`. Si está
protegido, pide su contraseña. A la izquierda están las páginas, con los
recuadros que tiene cada una; en el centro, la página; a la derecha, la
lista de recuadros y el color y las páginas de los seleccionados.

### Marcar

La ventana empieza con la herramienta *Censurar* (T), que marca por igual
texto y zonas:

* Arrastrar sobre un texto lo selecciona, y se hace un recuadro sobre cada
  una de sus líneas.
* Arrastrar en cualquier otra parte dibuja un recuadro: sobre una imagen, un
  dibujo, una página escaneada.
* Ctrl+arrastrar siempre dibuja un recuadro, aun sobre el texto.
* Un doble clic sobre una palabra marca solo esa palabra; sobre una imagen,
  la imagen entera.

El puntero muestra lo que va a pasar: un cursor de texto sobre el texto, una
cruz en otra parte. *Dibujar recuadros* (B) siempre dibuja recuadros, y
*Mano* (H) mueve la página en la ventana.

Un recuadro se mueve arrastrándolo y se redimensiona arrastrando sus bordes
y esquinas. Ctrl+clic lo añade a la selección, Mayús+arrastrar empieza uno
nuevo encima de otros, Supr borra los seleccionados y Ctrl+Z deshace.

Mientras no se aplican, los recuadros son transparentes, con un contorno
rojo (azul si están seleccionados, discontinuo si van en otras páginas); con
el ratón encima, un recuadro se ve como quedará una vez aplicado. *Ver ▸
Mostrar el resultado* (Ctrl+R) muestra la página entera como quedará.

### Un recuadro en muchas páginas

Un recuadro pertenece a la página donde se dibujó, pero puede ir también en
otras, para un encabezado, un pie de página o un sello que se repite en el
mismo lugar. Botón derecho sobre él ▸ *Páginas*: solo la suya, todas, las
impares, las pares, desde ella hasta el final, hasta ella o una lista como
`2-10, 15, LAST` (`LAST-1` es la penúltima; `12-` llega hasta el final). En
una página de otro tamaño, el recuadro conserva su posición, recortado a la
página. Un recuadro nuevo va siempre solo en su página, sea cual sea la
repetición del anterior.

### Las propiedades de un recuadro

Doble clic sobre un recuadro, o botón derecho ▸ *Propiedades…*:

* **Relleno**: el color del lugar una vez censurado, cualquiera, o *Sin
  color*, que elimina lo que hay debajo y no pinta nada.
* **Texto**: se escribe sobre el lugar (`CENSURADO`, `[nombre]`), con su
  color, su tamaño (tan grande como quepa, o uno propio) y su alineación, y
  repetido a lo largo del recuadro si se quiere.
* **Nota**: se muestra cuando el ratón está sobre el recuadro; nunca se
  escribe en el PDF.
* **Bloqueado**: el recuadro no se puede mover, redimensionar ni borrar.
* **Guardar como predeterminado para los recuadros nuevos**: los nuevos
  tendrán el mismo relleno y el mismo texto.

El color de los recuadros nuevos también se elige con el botón derecho
sobre la página.

### Códigos de censura

Botón derecho sobre un recuadro ▸ *Código de censura* escribe encima por qué
se censuró: los códigos de las excepciones de la FOIA estadounidense
(`(b)(1)` a `(b)(9)`) o de la Privacy Act (`(d)(5)`, `(j)(1)`…), o unos
propios. Un recuadro puede llevar varios, que se escriben separados por
comas: `(b)(6), (b)(7)(C)`. *Editar los códigos…* hace conjuntos de códigos
propios, copia los que vienen con el programa, y los importa y exporta como
archivos XML para compartirlos.

### Buscar y censurar

*Herramientas ▸ Buscar y censurar…* (Ctrl+F) busca:

* **Una palabra o frase**, distinguiendo mayúsculas o no, como palabras
  completas o como expresión regular.
* **Varias palabras o frases** a la vez, una en cada línea, escritas o
  leídas de un archivo de texto.
* **Patrones**: direcciones de correo, números de teléfono, números de
  tarjeta de crédito, fechas, números de identidad y cuentas bancarias
  (IBAN), en sus formas de Estados Unidos o en las de España y América
  Latina (`601 312 4478`, `14 de marzo de 2024`, un DNI, una cédula).

Busca en todas las páginas, en esta, desde esta hasta el final o en una
lista de páginas. Cada lugar encontrado aparece con las palabras de
alrededor, y un clic lo muestra en su página. *Marcarlos todos* o *Marcar
los seleccionados* pone recuadros sobre ellos, enteros o dejando visibles
algunos caracteres: *Dejar visibles algunos caracteres: los últimos 4*
conserva el final de un número de tarjeta, para que aún se pueda
distinguir. Una frase se encuentra aunque cruce un salto de línea, con
cualquier espaciado.

El botón derecho sobre una palabra ofrece censurarla en esa página o en
todas, y sobre un recuadro con texto debajo, censurar ese texto dondequiera
que esté.

### Aplicar la censura

*Archivo ▸ Guardar la copia censurada…* (Ctrl+S), o *Aplicar las N
censuras…* arriba en el menú del botón derecho, escribe una copia del
documento (`NOMBRE-redacted.pdf`) sin lo que hay debajo de los recuadros,
siempre como PDF corriente. El
original no cambia, salvo que se elija su mismo nombre, y entonces se
pregunta antes. Un documento protegido conserva su contraseña.

Luego se revisa la copia: cada palabra que estaba debajo de un recuadro se
busca, debajo del mismo recuadro, en la copia. Si alguna todavía se puede
leer, un aviso dice dónde; si ninguna, lo dice la barra de estado.

También se revisan los marcadores de la copia, antes de hacerle cualquier
otra cosa: un marcador puede nombrar lo que se censuró (un título que quedó
debajo de un recuadro, conservado como título de un marcador) o llevar a una
página que el documento no tiene. Un título se señala si tiene una palabra
que estaba debajo de un recuadro y no aparece en ninguna otra parte del
documento, o si más de la mitad de sus palabras estaban debajo de
recuadros. Para esos marcadores, una pregunta ofrece quitarlos, quitar todos
los marcadores o conservarlos.

*Archivo ▸ Guardar como* guarda la copia, esa vez, en la clase de PDF que se
elija allí: PDF corriente, PDF/A-1b, PDF/A-2b o PDF/A-3b (para archivo) o
PDF/X-4 (para imprenta), hechos por pdf2iso. Elegirla guarda en el
acto, y no se recuerda nada: el siguiente *Guardar* vuelve a ser un PDF
corriente. PDF/A y PDF/X no admiten protección,
así que la copia de un documento protegido sale sin contraseña.

Al cerrar la ventana, o al abrir otro documento, con recuadros que aún no se
han guardado en una copia censurada, se pregunta antes.

### Metadatos

*Archivo ▸ Metadatos…* (Ctrl+Mayús+M) muestra todos los metadatos del
documento, y permite cambiar los que tendrá la copia censurada:

* la información del documento: título, autor, asunto, palabras clave,
  creador, productor, las fechas de creación y de modificación (escritas
  como `2026-11-17 07:57:28 -05:00`, con un botón *Ahora*) y si se le aplicó
  el reventado (trapping) para imprenta;
* el idioma del documento (`es-CO`, `en-US`…);
* cualquier otro campo que un programa haya puesto ahí (una empresa, un
  número de expediente…), que puede cambiarse, y a los que pueden añadirse
  otros;
* los metadatos XMP, un paquete XML que puede repetir los campos de arriba y
  añadir otros.

Cada campo tiene un botón (✕) para quitarlo, y los metadatos XMP tienen el
suyo. *Quitar todo* deja la copia sin metadatos, y *Los del documento*
vuelve a mostrar los que tiene el documento. La copia recibe estos
metadatos al guardarse, después de cualquier saneamiento; el documento
abierto no cambia. Una copia puede guardarse con metadatos nuevos aunque no
tenga recuadros. Una copia PDF/A o PDF/X puede recibir de la conversión un
productor y un XMP propios.

### Información oculta

*Archivo ▸ Quitar información oculta…* muestra lo que el documento guarda
además de lo que muestran sus páginas, y cuánto de cada cosa: metadatos,
archivos adjuntos, marcadores, etiquetas de página (los números que un
visor muestra para las páginas, como 82, 83…, que pueden decir de dónde
salieron), comentarios y marcas, campos de formulario,
texto oculto (como la capa de texto de una página escaneada), enlaces,
acciones y JavaScript, miniaturas de las páginas y objetos que ya nada usa.
Guarda una copia sin lo que se marque, y no aplica los recuadros. *Archivo ▸
Sanear el documento…* lo quita todo de una vez. Para quitar parte de ello
cada vez que se guarda una copia censurada, se marca *Archivo ▸ Quitar
también metadatos, texto oculto, adjuntos y scripts*.

### Configuración

*Configuración ▸ Configuración…* guarda:

* el color de los recuadros nuevos;
* qué pasa con las imágenes debajo de un recuadro: dejar en blanco solo la
  parte de debajo (lo habitual), quitar la imagen entera o dejarlas;
* qué pasa con los dibujos debajo de un recuadro: quitar los que quedan del
  todo debajo (lo habitual), los que toca o ninguno;
* si quitar también metadatos, texto oculto, adjuntos y scripts;
* dónde está pdf2iso (véase "PDF/A y PDF/X");
* el color del contorno y la opacidad de los recuadros aún sin aplicar.

El texto debajo de un recuadro siempre se elimina.

*Configuración ▸ Idioma* cambia el idioma de la ventana (español o inglés),
y *Configuración ▸ Etiquetas en la barra de herramientas* muestra los
nombres de sus botones.

### Teclas

| Tecla | Qué hace |
|---|---|
| Ctrl+O | Abrir un documento |
| Ctrl+S | Guardar la copia censurada, como PDF corriente |
| Ctrl+Mayús+M | Metadatos |
| T, B, H | Las herramientas: Censurar, Dibujar recuadros, Mano |
| Ctrl+F | Buscar y censurar |
| Ctrl+R | Mostrar el resultado |
| Supr | Borrar los recuadros seleccionados |
| Ctrl+A, Esc | Seleccionar los recuadros de la página, no seleccionar ninguno |
| Ctrl+Z, Ctrl+Mayús+Z (o Ctrl+Y) | Deshacer, rehacer |
| RePág, AvPág, Ctrl+Inicio, Ctrl+Fin | Página anterior, siguiente, primera y última |
| Ctrl+0, Ctrl+9, Ctrl++, Ctrl+− | Ajustar la página, ajustar el ancho, acercar, alejar (también Ctrl+rueda) |
| Ctrl+, | Configuración |

### Ayuda

Cada botón y cada opción de los menús dice qué hace cuando el ratón está
encima, y los botones de la barra dan además su tecla. La línea bajo la
página recuerda cómo marcar. *Ayuda ▸ Acerca de* dice la versión.

### El idioma de la ventana

La ventana está en español o en inglés: *Configuración ▸ Idioma* la cambia
enseguida, sin cerrar el documento ni perder sus recuadros, y la elección se
guarda (`interface` en el archivo de configuración). Los diálogos del propio
Qt (abrir y guardar archivos, elegir un color) la siguen, cuando Qt tiene su
traducción.

Cada texto de la ventana se busca, por su inglés, en
`src/py_redact/locale/es.xml`; el que no está ahí se muestra en inglés. Otro
idioma solo necesita otro archivo allí, `locale/CÓDIGO.xml`, hecho como ese;
entonces aparece en *Configuración ▸ Idioma*. Una prueba comprueba que el
archivo español tenga todos los textos del programa, y ninguno más.

Qué elimina la censura
----------------------

Debajo de cada recuadro, py-redact elimina:

* el texto, letra por letra: un recuadro sobre media palabra elimina esa
  mitad;
* la parte de cada imagen que queda debajo, cuyos píxeles se dejan en
  blanco (o la imagen entera, o nada, según la configuración);
* los dibujos que quedan del todo debajo (o los que toca, o ninguno);
* las anotaciones (notas, resaltados, enlaces) y los campos de formulario
  que toca.

El texto escrito sobre un recuadro se dibuja en la página, pero no es texto
que pueda seleccionarse ni encontrarse. Después, al escribir la copia, se
quitan del archivo las fuentes y las imágenes que solo usaban las partes
eliminadas.

Una página escaneada es una imagen: las palabras que una persona lee en ella
son píxeles, y se borran como en cualquier imagen. Si la página tiene además
una capa de texto (de OCR), ese texto también se elimina, como cualquier
otro.

Configuración y archivos
------------------------

La configuración se guarda en un archivo TOML pequeño, `config.toml`, en la
carpeta de configuración del usuario: `~/.config/py-redact/` en Linux,
`~/Library/Application Support/py-redact/` en macOS y
`%APPDATA%\py-redact\` en Windows, o la que nombre `$PY_REDACT_CONFIG`. Bajo `[parameters]` tiene el idioma de la
ventana (`interface`), el aspecto de los recuadros nuevos (`redact_color`,
`box_text`, `box_text_color`, `box_font_size`, `box_align`,
`box_repeat_text`), lo que la censura hace con imágenes y dibujos
(`redact_images`, `redact_drawings`), si sanear (`redact_clean`), dónde
está pdf2iso (`pdfconform`), las formas de los patrones
(`pattern_language`) y el aspecto de los recuadros aún sin aplicar
(`mark_outline`, `mark_opacity`). Un valor que falte o esté mal da el
habitual, así que un archivo editado a mano nunca detiene el programa;
borrarlo devuelve todos los valores habituales.

Los códigos de censura propios están en `codes.xml`, en la misma carpeta. El
tamaño de la ventana, los archivos recientes y la última carpeta usada los
guarda Qt (`~/.config/py-redact/py-redact.conf` en Linux; en las
preferencias de macOS y en el registro de Windows).

Cómo funciona
-------------

La censura la hace [PyMuPDF](https://pymupdf.readthedocs.io/), que puede
sacar contenido de una página: en cada página, py-redact añade una anotación
de censura por cada recuadro que hay en ella, quita las anotaciones y campos
de formulario que tocan los recuadros, y las aplica; luego escribe la copia
sin los objetos que ya nada usa. La ventana está hecha con
[PySide6](https://doc.qt.io/qtforpython-6/) (Qt 6).

El programa está en `src/py_redact/`:

| Archivo | Qué tiene |
|---|---|
| `redact.py` | Los recuadros, su censura, la búsqueda, la revisión de la copia |
| `pagesel.py` | Listas de páginas (`2-10, 15, LAST`) |
| `patterns.py` | Los patrones de Buscar y censurar |
| `codes.py` | Códigos y conjuntos de códigos de censura |
| `hidden.py` | La información oculta: qué tiene un documento, y quitarla |
| `metadata.py` | Los metadatos: leerlos, y darle a una copia exactamente los elegidos |
| `conform.py` | PDF/A y PDF/X, por medio de pdf2iso |
| `settings.py`, `config.py` | La configuración y su archivo |
| `interface.py`, `locale/es.xml` | El idioma de la ventana |
| `gui/window.py` | La ventana |
| `gui/menus.py`, `gui/saving.py`, `gui/thumbnails.py`, `gui/common.py` | Sus menús, el guardado con sus revisiones, la lista de páginas y lo que comparten |
| `gui/canvas.py` | La página y sus recuadros |
| `rendering.py`, `gui/renderer.py` | El dibujo de las páginas en procesos propios |
| `worker.py`, `gui/background.py` | El guardado y la revisión de la copia en un proceso propio |
| `gui/find.py`, `gui/props.py`, `gui/prefs.py`, `gui/codes_dialog.py`, `gui/hidden_dialog.py`, `gui/meta_dialog.py` | Los diálogos |

Las páginas se dibujan en dos procesos propios, uno para la página que se
muestra y sus vecinas y otro para las miniaturas. Mientras PyMuPDF dibuja
una página, Python no puede hacer otra cosa, y una página escaneada tarda
un quinto de segundo; dibujada en el proceso de la ventana, cada cambio de
página la detendría ese tiempo. Así, un clic en una miniatura la muestra
ampliada al instante, y la página la reemplaza en cuanto está dibujada; una
página que ya no se quiere no se dibuja. Las últimas páginas dibujadas se
guardan, y la siguiente y la anterior se dibujan por adelantado. Si esos
procesos no pueden arrancar, la ventana dibuja las páginas ella misma.

Por la misma razón, la copia censurada se escribe, y luego se revisa, en un
proceso propio; la ventana sigue dibujándose y, pasado un momento, muestra
lo que se está haciendo. Mientras se escribe la copia, *Cancelar* la
detiene sin dejar nada a medias; las revisiones no se pueden detener,
porque una copia guardada sin revisar parecería tan segura como una
revisada. El PDF/A o PDF/X lo hace pdf2iso, y la ventana lo espera de la
misma manera.

`docs/DESCRIPCIÓN_es.md` describe el programa con más detalle.

Pruebas
-------

    $ uv run python tools/test.py

corre cada archivo de pruebas en un pytest propio, tantos a la vez como
procesadores haya (`-j N` lo cambia), primero los más lentos; así las corren
también la publicación y el `%check` del RPM. `uv run pytest` las corre una
tras otra.

Hay 122 pruebas. Cubren la censura (de texto, imágenes, dibujos, anotaciones,
páginas giradas y archivos protegidos), la búsqueda y sus patrones, los
códigos de censura, la información oculta, la configuración y la ventana,
manejada como la manejaría un usuario: dibujando, moviendo y redimensionando
recuadros con el ratón, marcando texto, buscando, guardando y haciendo PDF/A
y PDF/X cuando pdf2iso está instalado; también el dibujo de las páginas y
el guardado en procesos propios, y los instaladores. Una prueba comprueba que cada
texto de la ventana tenga su traducción al español. El RPM las vuelve a
correr todas al construirse, con el Python y los paquetes de Fedora.

Versión
-------

Esta es la versión 1.0.13 de py-redact. `py-redact --version` dice cuál está
instalada.

- 1.0.13:
  - El instalador para Linux y macOS está en Python: `install/install.sh`
    solo busca un Python 3.14 o posterior y corre `install/install.py`, que
    hace lo demás, como antes.
- 1.0.12:
  - Las versiones se publican solo en GitHub. Cada versión se deposita
    también en Zenodo, con un DOI. La publicación manda primero el RPM a
    Copr, antes de la etiqueta, para que una construcción fallida la detenga
    antes de publicar nada.
- 1.0.11:
  - Cada versión firmada: cada archivo publicado va con su firma (`.asc`),
    con `SHA256SUMS` y su firma, y con la clave pública; la etiqueta
    también se firma.
- 1.0.10:
  - La lista del software libre que usa py-redact, con sus licencias, en
    `docs/SOFTWARE_es.md` (y en inglés).
- 1.0.9:
  - En macOS, la barra de menús llama al programa py-redact, no Python. La
    AppImage es más liviana (de 88 a 73 MB), sin las partes de Qt y de
    Python que el programa no usa. El RPM se construye también para Fedora
    44. En las máquinas de GitHub, el programa se abre ahora también en la
    pantalla de Windows, macOS y Linux, para censurar un documento.
- 1.0.8:
  - La AppImage lleva PyMuPDF y PySide6 en las versiones con que corren las
    pruebas (las de uv.lock), no las más nuevas de PyPI: PyMuPDF 1.28 en
    lugar de 2.1.
- 1.0.7:
  - Los instaladores se corren ahora con cada cambio en Windows, macOS y
    Linux (GitHub Actions), con las pruebas sobre el programa instalado. Así
    se encontró y se corrigió: el instalador de macOS se detenía a medias
    (su chmod no acepta --); en Windows, guardar sobre el original fallaba,
    porque los procesos que dibujan las páginas lo tenían abierto; y un
    error al renombrar una copia quedaba oculto detrás de otro.
- 1.0.6:
  - Guardar ya no detiene la ventana: la copia se escribe y se revisa en un
    proceso propio (en 300 páginas con 5100 recuadros, la parada más larga
    pasó de 5 segundos a una décima), con un diálogo que dice lo que se está
    haciendo; mientras se escribe la copia, Cancelar la detiene.
- 1.0.5:
  - El código de la ventana está dividido: sus menús, el guardado con sus
    revisiones y la lista de páginas tienen módulos propios (gui/menus.py,
    gui/saving.py, gui/thumbnails.py, con gui/common.py); nada cambia para
    el usuario.
- 1.0.4:
  - Las palabras de una página se leen de una sola manera, para seleccionar
    texto, para las revisiones después de guardar y para el menú de un
    recuadro; la página que se muestra las guarda, de modo que un doble clic
    o un menú no vuelve a leerlas.
- 1.0.3:
  - Buscar es diez veces más rápido (en 300 páginas, de 15 segundos a 1,5),
    y el texto de cada página se guarda una vez leído, de modo que la
    búsqueda siguiente en el mismo documento no vuelve a leerlo.
- 1.0.2:
  - Las revisiones después de guardar son mucho más rápidas en documentos
    grandes: cada página se lee una vez para todos sus recuadros (en 300
    páginas con 5100 recuadros, revisar la copia pasó de 140 segundos a 2, y
    los marcadores de 85 a 1), y los marcadores no se revisan si la copia no
    tiene.
- 1.0.1:
  - Un icono nuevo, con color: una página con dos líneas tachadas y un
    marcador rojo, dibujado más simple para los tamaños pequeños.
- 1.0.0:
  - Instaladores para Linux, macOS y Windows (`install/`), que instalan
    py-redact desde su código para correr con Python 3.14 o posterior, en
    un entorno propio, con una entrada en el menú del sistema (una
    aplicación en `~/Applications` en macOS, el menú Inicio en Windows).
  - Las páginas se dibujan en procesos propios, así que la ventana nunca
    las espera: un clic en una miniatura la muestra ampliada al instante, y
    la página llega en cuanto está dibujada; los clics rápidos ya no se
    acumulan.
  - En Windows, pdf2iso se ejecuta con Python.
- 0.4.9:
  - La ventana es más ligera. Cada página se dibuja una vez y se guarda,
    así que trazar, mover o cambiar de color un recuadro ya no la vuelve a
    dibujar; la página siguiente y la anterior se preparan mientras la
    ventana está quieta, y solo se redibujan las miniaturas cuyos
    recuadros cambiaron.
- 0.4.8:
  - La ventana responde con documentos grandes. Marcar miles de lugares
    toma un segundo (podía tomar minutos), las miniaturas se dibujan de a
    una, primero las que están a la vista, y *Buscar y censurar* lee cada
    página una sola vez para todos sus términos, muestra cuánto lleva y
    puede detenerse.
- 0.4.7:
  - *Archivo ▸ Metadatos…* (Ctrl+Mayús+M) muestra todos los metadatos del
    documento (información del documento, otros campos, idioma, XMP) y
    permite cambiar los que tendrá la copia censurada, con un botón para
    quitar cada campo. Una copia puede guardarse con metadatos nuevos
    aunque no tenga recuadros.
- 0.4.6:
  - Los PDF/A y PDF/X los hace pdf2iso, el nombre nuevo de py-pdfconform;
    el nombre antiguo se sigue buscando.
- 0.4.5:
  - Al guardar, también se revisan los marcadores de la copia: los que
    nombran lo que estaba debajo de los recuadros, o que no llevan a
    ninguna página, pueden quitarse, o todos los marcadores.
  - Las etiquetas de página (los números que un visor muestra para las
    páginas) son una clase de información oculta, que *Quitar información
    oculta* y *Sanear* quitan.
- 0.4.4:
  - La documentación ya no nombra otros programas de censura. El programa
    es el mismo.
- 0.4.3:
  - *Guardar* siempre escribe un PDF corriente. *Archivo ▸ Guardar como*
    escribe PDF/A o PDF/X (o un PDF corriente) esa vez, en cuanto se elige,
    y no recuerda nada; la clase de PDF ya no es parte de la configuración.
  - Se necesita Python 3.14 o posterior (antes, 3.15); la AppImage lleva
    Python 3.14.
- 0.4.2:
  - *Archivo ▸ Guardar como* guarda en el acto en la clase de PDF elegida
    (PDF, PDF/A, PDF/X), que queda marcada para las veces siguientes;
    antes solo la elegía, y luego había que elegir *Guardar*.
- 0.4.1:
  - La documentación está completa, en español y en inglés: qué se necesita,
    cómo conseguir el programa, una entrada en el menú, actualizar,
    desinstalar, qué hay dónde, ayuda, el idioma de la ventana, esta
    historia, antecedentes y fuentes.
  - *Configuración ▸ Configuración… ▸ pdf2iso* dice dónde está
    pdf2iso, y cuál se usará; sin ello, py-redact lo busca también en
    `~/bin` y `~/.local/bin` y con la extensión `.py`. Antes, abierto desde
    el menú del escritorio, a menudo no lo encontraba, y PDF/A y PDF/X
    aparecían siempre desactivados.
- 0.4.0:
  - Buscar y censurar busca varias palabras o frases
    a la vez (escritas o leídas de un archivo de texto) y patrones
    (direcciones de correo, números de teléfono, de tarjeta de crédito y de
    identidad, fechas, IBAN), en sus formas de Estados Unidos o en las de
    España y América Latina; puede dejar visibles algunos caracteres de
    cada lugar.
  - Códigos de censura: los conjuntos de la FOIA y la Privacy Act
    estadounidenses, y los propios, varios en un recuadro; un editor hace,
    copia, importa y exporta conjuntos.
  - Con el ratón encima, un recuadro se ve como quedará una vez aplicado.
  - *Archivo ▸ Quitar información oculta…* muestra lo que un documento
    guarda además de sus páginas, clase por clase, y quita lo marcado;
    *Sanear* lo quita todo.
  - El color del contorno y la opacidad de los recuadros aún sin aplicar
    son parte de la configuración.
  - Esta documentación, en español y en inglés, con capturas de pantalla.
  - *Configuración…* tiene la tecla Ctrl+,.
- 0.3.0:
  - Una sola herramienta para texto y zonas (sobre un texto lo
    selecciona, en otra parte dibuja un recuadro; Ctrl+arrastrar siempre
    dibuja uno); un doble clic marca una palabra o una imagen; una
    herramienta de mano.
  - Las propiedades de un recuadro: un relleno de cualquier color o
    ninguno, un texto escrito encima (color, tamaño, alineación,
    repetición), una nota, un bloqueo y *Guardar como predeterminado para
    los recuadros nuevos*.
  - Los recuadros aún sin aplicar son transparentes, con un contorno rojo;
    *Aplicar las N censuras…* está en el menú del botón derecho; la copia
    se revisa al guardarla.
  - *Archivo ▸ Sanear el documento…*.
  - La copia puede guardarse como PDF/A-1b, PDF/A-2b, PDF/A-3b o PDF/X-4,
    con pdf2iso.
  - Iconos en la barra de herramientas, del tema del escritorio o propios;
    *Configuración ▸ Etiquetas en la barra de herramientas*.
- 0.2.0:
  - *Buscar y censurar*: una palabra, una frase o una expresión regular, en
    todas las páginas o en algunas, aunque crucen un salto de línea.
  - La herramienta de texto es la inicial, y también mueve recuadros.
  - Menús del botón derecho que ofrecen lo que corresponde donde se abren
    (una palabra, un recuadro con texto debajo, la página); un menú
    *Herramientas*.
  - El botón derecho sobre un recuadro da sus páginas y su color; un
    recuadro nuevo ya no toma las páginas del anterior; el color de los
    recuadros nuevos es parte de la configuración; un diálogo de
    configuración (imágenes, dibujos, saneamiento); marcar texto.
- 0.1.0:
  - La primera versión: una ventana para dibujar recuadros en las páginas,
    repetirlos en otras y elegir su color (también blanco), y guardar una
    copia censurada; en español y en inglés; como AppImage y como RPM.

Antecedentes
------------

Escribí py-redact como compañero de otros dos programas míos para
documentos PDF, [py-foliation](https://github.com/nivaca/py-foliation), que
cambia las etiquetas de página, y
[py-imposition](https://github.com/nivaca/py-imposition), que impone páginas
para la imprenta. Tiene su forma: la interfaz en dos idiomas, el archivo de
configuración, los paquetes y la manera de publicarlos vienen de
py-foliation, y las listas de páginas, de py-imposition.
`docs/DESCRIPCIÓN_es.md` lo describe con más detalle.

Fuentes
-------

- [PyMuPDF](https://pymupdf.readthedocs.io/), de Artifex Software, sobre la
  biblioteca MuPDF: la censura, la lectura del texto y el dibujo de las
  páginas. GNU AGPL 3.
- [PySide6](https://doc.qt.io/qtforpython-6/), Qt para Python, de The Qt
  Company: la ventana. GNU LGPL 3.
- [pdf2iso](https://github.com/nivaca/pdf2iso), del autor, con
  [Ghostscript](https://www.ghostscript.com/) y
  [pikepdf](https://pikepdf.readthedocs.io/): PDF/A y PDF/X.
- Los códigos de la Freedom of Information Act estadounidense, 5 U.S.C.
  § 552(b), y de la Privacy Act de 1974, 5 U.S.C. § 552a(d)(5), (j) y (k):
  los dos conjuntos de códigos de censura que vienen con el programa.
- Los iconos de la barra de herramientas siguen los nombres de la
  [especificación de nombres de iconos de freedesktop](https://specifications.freedesktop.org/icon-naming-spec/),
  para que se usen los del propio escritorio; los del programa, para cuando
  el escritorio no los tiene, se dibujaron para él.

Licencia
--------

py-redact es software libre: puede redistribuirse y modificarse bajo los
términos de la Licencia Pública General de GNU publicada por la Free
Software Foundation, versión 3 o (a elección de quien lo use) cualquier
versión posterior. Se distribuye SIN NINGUNA GARANTÍA; véase el archivo
[LICENSE](LICENSE).

PyMuPDF está bajo la Licencia Pública General Affero de GNU, versión 3, y
PySide6 bajo la Licencia Pública General Reducida de GNU, versión 3; la
AppImage lleva ambos. [docs/SOFTWARE_es.md](docs/SOFTWARE_es.md) da la
lista de todo el software libre que usa py-redact, con sus licencias.

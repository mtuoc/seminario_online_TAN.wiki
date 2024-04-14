# 1. Introducción

Esta primera semana del seminario vamos a hacer las siguientes actividades:

* Lectura recomendada: [La traducción automática neuronal](https://github.com/mtuoc/seminario_online_TAN/blob/main/semana_1/Traducci%C3%B3%20autom%C3%A0tica%20neuronal-rev-spa.pdf), unos materiales docentes de la UOC que he escrito y que pueden ser una buena introducción a las redes neuronales y a la traducción automática neuronal. Quien tenga ganas podrá hacer unos "experimentos" sencillos con redes neuronales y word embeddings.
* Inspeccionar el principal repositorio de corpus paralelos: [Opus Corpora](https://opus.nlpl.eu/).
* Conseguir un entorno de trabajo que incluya un terminal de Linux y aprender las instrucciones básicas de Unix.
* Aprender las instrucciones de Unix que nos permiten hacer un preprocesado básico de corpus paralelos.


* Aprender a ejecutar scripts escritos en Python.

# 2. Lectura recomendada

Esta semana aconsejo leer unos materiales docentes de la UOC que he preparado para diversas asignaturas: [La traducción automática neuronal](https://github.com/mtuoc/seminario_online_TAN/blob/main/semana_1/Traducci%C3%B3%20autom%C3%A0tica%20neuronal-rev-spa.pdf). Creo que es una buena introducción a las redes neuronales y a los sistemas de traducción automática neuronal.

Estos materiales tienen un repositorio de Github asociado: [https://github.com/aoliverg/materiales-TAN](https://github.com/aoliverg/materiales-TAN) donde hay una serie de programas que permiten hacer algunos experimentos con redes neuronales y embeddins que son interesantes. Durante esta semana los comentaré por si alguien quiere hacerlos. Antes de hacerlos, mirad un poco más adelante donde hablo de Python.

# 3. Repositorio de corpus paralelos: Opus Corpora

Para entrenar sistemas TAN necesitaremos disponer de un corpus paralelo de tamaño suficiente. Existen diversos repositorios en Internet de donde podemos obtener corpus paralelos para diversos pares de lenguas y especialidades. Hay un repositorio que destaca principalmente: [Opus Corpora](https://opus.nlpl.eu/). Acceded a este recurso e inspeccionadlo detenidamente. Como veréis, hay un buscador donde podéis poner la lengua de partida y la de llegada. Si ponés de partida Inglés y de llegada Español, y observad cuántos corpus salen. Os aparece una tabla con estadísticas básicas de número de segmentos y tokens. Es importante que cada nombre de corpus es un enlace y al clicar váis a una página donde se explican los detalles del corpus especificado.

Un aspecto muy importante a tener en cuenta sobre estos corpus es que la lengua de partida del corpus no tiene porqué ser la lengua real original y la de llegada la traducción. Por ejemplo en un corpus inglés - español, en un segmento quizás sea el inglés el original y el español la traducida, pero en otro puede ser alrevés o incluso que las dos lenguas sean en realidad la traducción de una tercera lengua que sería el original. Mirando la descripcio detallada del corpus podremos saber, o mejor dicho, intuir, si son en realidad los origininales o no. 

Otro aspecto es que algunos de los corpus son realmente enormes y la descarga necesita bastante tiempo y necesitas además bastante disco duro en el ordenador.

Ahora bajad algun corpus pequeño, por ejemplo el EMEA con poco más de 1M de segmentos (no bajéis ahora el ELRC-EMEA, que es mucho más grande. Veréis que lo podéis bajar en formato Moses y en formato TMX. Bajad los dos formatos, descomprimid los archivos si es necesario y observad (abriéndolo en un buen editor de textos (un poco más adelante pongo algunos consejos sobre qué editores de texto son adecuados). NO hagáis esto con corpus de mucho más de 1M segmentos, ya que seguramente se os colgará el editor.

## Sobre buenos editores de texto

No confundáis editores de texto con procesadores de texto (como Microsoft Word, Open/Libre Office Documents, etc.) Para abrir los archivos de corpus, scripts, etc. que utilizaremos en este curso utilizad un buen editor de textos:

* Para Windows una muy buena opción y de software libre es: [Notepad++](https://notepad-plus-plus.org/). NO utilicéis el bloc de notas que viene por defecto en Windows.
* Para Linux una buena opción és Geany.
* Para Mac, el editor que viene por defecto, Edit, es adecuado para lo que tenemos que hacer en el curso.

# 4. Utilizar Linux en tu ordenador
## 4.1. ¿Porqué necesitamos trabajar en un terminal Unix/Linux?

El primer punto que va a generar algo de incomodidad en algunos participantes en este seminario es la necesidad de realizar la mayoría de las acciones (aunque no todas) en un Terminal bajo comandos de Unix (es decir, un Terminal de Linux o Mac). Voy a exponer algunos de los motivos principales:

* El sistema operativo Unix hace un tratamiento muy eficiente de archivos grandes y el propio sistema operativo despone de comandos para el procesamiento básico de archivos de texto. Dado que los corpus paralelos con los que trabajemos estarán en formato texto, esta capacidad de tratar archivos grandes nos será de gran ayuda.
* La mayoría de herramientas que utilizaremos se han desarrollado en entornos Linux y funcionan boen en este sistema operativo. Muchas de las herramientas (aunque no todas) funcionan también en Windows o Mac.
* La mayoría de herramientas que utilizaremos no disponen de interfaz gráfica de usuario y funcionan únicamente en terminal. Hay dos razones principales para esto: (1) el desarrollo de interfaces gráficas de usuario lleva mucho tiempo; (2) los programas en terminal se pueden ejecutar fácilmente desde otros scripts, lo que facilita enormemente la automatización de tareas.
* En entornos reales se trabaja con servidores potentes a los que nos conectamos remotamente deste un terminal, con lo que nuestro terminal se convertirá en el propio terminal del servidor.

Pero no os preocupéis, aprender el uso del terminal y las instrucciones básicas de Unix es fácil y es con lo que empezaremos en este seminario. Al final del seminario seréis unos expertors en el uso de un terminal Unix.

## 4.2 Opciones para tener un terminal Unix

Disponemos de diversas opciones para tener a nuestra disposición un terminal Unix:

* Tener un ordenador con Linux instalado
* Tener un ordenador Mac
* En Windows (10 o superior) instalar WSL (Windows Subsystem for Linux)
* Utilizar máquinas virtuales
* Conectarte a un servidor Linux remoto

Vamos a comentar brevemente cada una de estas opciones a continuaciónm

### 4.2.a Tener un ordenador con Linux instalado

Evidentemente, la mejor opción para disponer de un terminal Linux es disponer de un ordenador con Linux instalado. Es posible adquirir ordenadores con Linux instalado (con lo que te ahorras algo de dinero en la adquisición del sistema operativo propietario). Pero también es posible que tengáis acceso a algún ordenador algo obsoleto que ya no utilicéis y esté cogiendo polvo en algún rincón. Si es así, es el momento de darle una nueva vida a este ordenador e instalarle alguna distribución de Linux. Dos buenas opciones, dependiendo de si el ordenador es muy antiguo o no, son las que os pongo a continuación. Pero cualquier distribución va a servir sin problemas:

* Si el ordenador no es demasiado antiguo y dispone al menos de 4 GB de Ram: [Ubuntu 22.04](https://releases.ubuntu.com/jammy/). [Tutorial de instalación](https://ubuntu.com/tutorials/install-ubuntu-desktop#1-overview)
* Si el ordenador es más obsoleto se puede optar por instalar una distribución más ligera, como por ejemplo [Xubuntu](https://xubuntu.org/). [Tutorial de instalación](https://linuxsimply.com/linux-basics/os-installation/single-os/xubuntu/)

### 4.2.b Tener un ordenador Mac

Si trabajas con un ordenador con sistema operativo Mac puedes utilizar el terminal directamente, ya que es un terminal Unix. Algunos de los programas o librerías quizás no sean compatibles o se instale¡n de manera diferente que en un entorno Linux. 

### 4.2.c En Windows (10 o superior) instalar WSL (Windows Subsystem for Linux).

A partir de la versión 10 de Windows existe la posibilidad de instalar un subsistema de Linux de forma nativa como si fuese una aplicación más del Microsoft Store. La instalación es muy sencilla, pero en algunos ordenadores pueden surgir problemas de configuración. Todos estos problemas están bien documentados y buscando en Internet por el código de error que aparece suele ser suficiente para solucionar todos estos problemas.

Así pues, para instalarlo hay dos opciones:

* Buscar en la Microsoft Store una distribución de Linux, por ejemplo Ubuntu 22.04. Si tienes disponible Microsoft Store, utiliza esta opción e instálala directamente desde aquí.
* Si no tienes disponible Microsoft Store puedes optar por una instalación manual. Sigue las instrucciones de [Instalación de Linux en Windows con WSL](https://learn.microsoft.com/es-es/windows/wsl/install)


Una vez instalado, pon en marcha WSL y, si todo funciona bien, os pedirá un usuario y contraseña de administrador. Recordad estos datos ya que serán necesarios. Cuando pones la contraseña no aparece nada en pantalla, pero sí que estás escribiendo. Después te hace repetir la contraseña.

Una vez instalado el sistema, tendremos un sistema Linux con un sistema de directorios propio de Linux. Ahora bien, será también posible acceder a las unidades del sistema Windows, ya que se montan automáticamente cada vez que pongamos en marcha el subsistema Linux. Si queremos acceder a la unidad C de Windows, podemos hacer:

`cd /mnt/c`

Si utilizamos una unidad de Windows mientras trabajamos con el subsistema Linux, podremos hacer las operaciones habituales de archivos tanto desde Linux, como desde Windows. Por ejemplo, queremos crear un directorio y no nos acordamos del comando Linux, podemos abrir el Explorador de archivos de Windows y crear el subdirectorio con esta aplicación. También podremos editar los archivos con nuestro editor favorito de Windows.

### 4.2.d Utilizar máquinas virtuales

Para poder utilizar máquias virtuales es necesario instalar un programa específico. Existen diversas opciones y en este curso proponemos el uso de VirtualBox (que está disponible tanto para Windows como para Linux y Mac). El proceso de obtención e instalación se explica en detalle en el siguiente enlace: [https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)

Un aspecto muy importante a tener en cuenta es si tu ordenador es de 32 o 64 bits y si el Sistema Operativo, independientemente de que sea Windows, Linux o Mac, es de 32 o 64 bits. Si es de 32 bits solo podréis utilizar máquinas virtuales de 32 bits y si es de 64 bits podréis utilizar tanto máquinas virtuales de 32 bits como de 64 bits. Comprueba si tu ordenador funciona con un sistema operativo de 32 o 64 bits. La mayororía de los sistemas actuales serán de 64 bits.

Si VirtualBox no te funciona es posible que la posibilidad de virtualizar esté desactivada por Bios. Para solucionar esto se tienen que seguir los siguientes pasos:

1. Entrar en la Bios del sistema. Para ello se tiene que reinicializar el ordenador y mientras se reinicializa pulasr una tecla determinada. Esta tecla puede variar según el fabricante del ordenador. Habitualmente son las siguientes (lista obtenida de [https://www.tomshardware.com/reviews/bios-keys-to-access-your-firmware,5732.html](https://www.tomshardware.com/reviews/bios-keys-to-access-your-firmware,5732.html))

* ASRock: F2 or DEL
* ASUS: F2 for all PCs, F2 or DEL for Motherboards
* Acer: F2 or DEL
* Dell: F2 or F12
* ECS: DEL
* Gigabyte / Aorus: F2 or DEL
* HP: F10
* Lenovo (Consumer Laptops): F2 or Fn + F2
* Lenovo (Desktops): F1
* Lenovo (ThinkPads): Enter then F1.
* MSI: DEL for motherboards and PCs
* Microsoft Surface Tablets: Press and hold volume up button.
* Origin PC: F2
* Samsung: F2
* Toshiba: F2
* Zotac: DEL

2. Una vez en la Bios se tiene que activar la virtualización. Para ello se tiene que ir al menú adecuado y activar la opción adecuada. Podrás encontrar estas opciones haciendo una búsqueda en google que inclya "activate virtualization bios" y tu marca y modelo de ordenador. Por ejemplo, si buscas: "enable virtualization hp pavilion" encontrarás la página [https://support.hp.com/us-en/document/c04760917] que te ofrece todos los detalles.

Si siguiendo estos pasos todavía no has podido solucionar los problema con la virtualización, puedes consultar el siguiente [hilo del fórum](https://forums.virtualbox.org/viewtopic.php?f=6&t=63029) o bien consultar a tu profesor.

## Importar una máquina virtual

Puedes descargar e instalar la siguente máquina virtual:

* [http://lpg.uoc.edu/MT-course/UbuntuServer-20.04.ova](http://lpg.uoc.edu/MT-course/UbuntuServer-20.04.ova)
  
que está en formato .ova.

Para importar una máquina virtual seguid los siguientes pasos:

* Descarga la máquina virtual
* Abre Virtual Box y ves a **File > Import Appliance**
* En unos minutos la máquina virtual estará disponible

## Acceso de la máquina virtual a la red

Es importante que nuestra red de trabajo asigne una IP válida a la máquina que permita que podamos enviar y recuperar achivos de la máquina virtual y de acceso a Internet a la máquina cuando sea necesario.

Para conseguir esto, antes de poner en marcha la máquina virtual tenemos que seleccionar la máquina e ir a **Settings > Network** y seleccionar la opción **Attached to - Bridged adapter**. En name seleccionar alguna **ethX** o **wlanX** dependiendo si estás conectados a la red por cable o por wifi. La pantalla de configuración tendría que quedar de manera parecida a la que aparece en la siguiente figura:

![](https://github.com/aoliverg/imageswiki/blob/main/MVnetwork.png)

### 4.2.d Conectarte a un servidor Linux remoto

Tanto desde un terminal Linux o Mac como desde la pantalla símbolo de sistema de windows (cmd) es posible conectarse remotamente a un terminal de un servidor mediante el protocolo ssh. Para ello necesitas tener un usuario y una contraseña en el servidor, la IP y el puerto que utiliza el servidor para el protocolo ssh (por defecto es el 22).

Por ejemplo, si tenemos acceso ssh a un servidor con IP 123.45.67.89, que utiliza el puerto estándar y el usuario es aoliverg, podemos escribir en Terminal o Símbolo de sistema:

`ssh -l aoliverg 123.45.67.89`

Y aparecerá una pantalla de terminal que te pedirá la contraseña. Una vez la escribes, te aparecerá el propio terminal del servidor y podrás trabajar normalmente.

Si el servidor para el protocolo ssh utiliza un puerto diferente del estándar (que es el 22), se tendrá que indicar el puerto. Por ejemplo, si utiliza el 55000, escribiremos:

`ssh -p 55000 -l aoliverg 123.45.67.89`

###4.2.e ## Carga y descarga de archivos a la máquina virtual (o cualquier servidor)

Cuando trabajemos con una máquina virtual o con un servidor externo necesitaremos transferir archivos, tanto desde nuestro ordenador a la máquina virtual o servidor como de la máquina virtual o servidor a nuestro ordenador. Esto lo podemos hacer de dos maneras:

### Desde terminal con scp

Desde el propio terminal de Linux o Mac, y desde el Símbolo de sistema de Windows (en algunas updates de Windows 10), mediante la instrucción **scp**. Para transferir el archivo *texto.txt* de nuestro ordenador (si está en el directorio de trabajo del Terminal, si no, hay que indicar la ruta completa), al servidor (con IP 123.456.789 y con el usuario llamado "usuario") al directorio /home/usuario/directoriodellegada, podemos escribir:

```scp texto.txt usuario@123.456.789:/home/usuario/directoriodellegada``` 

Si queremos transferir del servidor al ordenador podemos hacer:

```scp usuario@123.456.789:/home/usuario/directoriodellegada/texto.txt .```

Recuerda que si trabajas con las máquinas virtuales que ofrecemos el usuario es mtuoc y la contraseña mtuoc.

Para saber la IP que tiene asignada la máquina virtual tienes que escribir:

```ifconfig```

Y la IP será la cifra junto a inet (213.73.33.35) en siguiente ejemplo:

![](https://github.com/aoliverg/imageswiki/blob/main/IPMV.png)

Si el servidor utiliza para ssh un puerto diferente del estándar (el 22) tendremos que añadir -P y el puerto (en el ejemplo el 5555):

```scp -P 5555 texto.txt :/home/usuario/directoriodellegada```

```scp -P 5555 :/home/usuario/directoriodellegada/texto.txt .```

Atención, la **P** va en mayúsculas, a diferencia de cuando especificamos el puerto con ssh que va en minúscula.

### Utilizando Filezilla

Tanto en Linux como en Windows y Mac podemos utilizar la aplicación Filezila. 

![](https://github.com/aoliverg/imageswiki/blob/main/Filezilla.png)

Una vez proporcionados los datos de acceso veremos dos listas de archivo, la izquierda correspondiente al ordenador local y la derecha al servidor. El uso es muy intuitivo y toda la información se puede encontrar en la documentación del programa. Recordad que los cambios que se puedan producir fuera de Filezilla no se actualizan automáticamente en la pantalla del programa y es necesario hacer clic en el botón **Refresh the file and folder list**.


Cuando trabajemos con el servidor necesitaremos transferir archivos, tanto desde nuestro ordenador al servidor como del servidor a nuestro ordenador. Esto lo podemos hacer de dos maneras:

Desde el propio terminal de Linux o Mac, y desde el Símbolo de sistema de Windows (en algunas updates de Windows 10), mediante la instrucción scp. Para transferir el archivo texto.txt de nuestro ordenador (si está en el directorio de trabajo del Terminal, si no, hay que indicar la ruta completa), al servidor (con IP 123.456.789 y con el usuario llamado "usuario") al directorio /home/usuario/directoriodellegada, podemos escribir:

```
scp texto.txt usuario@123.456.789:/home/usuario/directoriodellegada
```

Si queremos transferir del servidor al ordenador podemos hacer:

```
scp usuario@123.456.789:/home/usuario/directoriodellegada/texto.txt .
```

Recuerda que si trabajas con las máquinas virtuales que ofrecemos el usuario es mtuoc y la contraseña mtuoc.

Para saber la IP que tiene asignada la máquina virtual tienes que escribir:

```
ifconfig
```

Y la IP será la cifra junto a inet (213.73.33.35) en siguiente ejemplo:

![](https://github.com/aoliverg/imageswiki/blob/main/IPMV.png)

Si el servidor utiliza para ssh un puerto diferente del estándar (el 22) tendremos que añadir -P y el puerto (en el ejemplo el 5555):

```
scp -P 5555 texto.txt :/home/usuario/directoriodellegada

scp -P 5555 :/home/usuario/directoriodellegada/texto.txt .
```

Atención, la P va en mayúsculas, a diferencia de cuando especificamos el puerto con ssh que va en minúscula.

Tanto en Linux como en Windows y Mac podemos utilizar la aplicación Filezila. 

![](https://github.com/aoliverg/imageswiki/blob/main/Filezilla.png)

Una vez proporcionados los datos de acceso veremos dos listas de archivo, la izquierda correspondiente al ordenador local y la derecha al servidor. El uso es muy intuitivo y toda la información se puede encontrar en la documentación del programa. Recordad que los cambios que se puedan producir fuera de Filezilla no se actualizan automáticamente en la pantalla del programa y es necesario hacer clic en el botón Refresh the file and folder list. 


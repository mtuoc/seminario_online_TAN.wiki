## Introducción

En este anexo presentaremos los comandos básicos de Unix que se tienen que conocer si pretendemos ejecutar algún programa o script bajo Terminal. Este anexo se puede considerar una guía básica de supervivencia de Unix. El uso de Terminal de Linux o Mac es muy similar que el uso de Símbolo de sistema de Windows, pero algunas instrucciones son diferentes.

En primer lugar presentamos una pequeña introducción escrita de los comandos básicos y al final presentamos un vídeo resumen.

## Ejecutar Terminal

Esto dependerá de si estás en Mac o en Linux y de la distribución concreta de Linux. Pero en todos los casos la aplicación se llama Terminal y se puede buscar donde están todas las aplicaciones.

## ¿Dónde estoy?

Cuando ejecutes Terminal aparecerá algo como lo siguiente:

```usuario@ordenador:~$``` 

Donde usuario será tu usuario y ordenador el nombre que tenga tu máquina. Si no tiene nombre asignado, quizás aparezca la IP asignada a la máquina. No aparece ninguna información sobre el directorio actual porque estarás en el directorio home del usuario en cuestión. Más adelante, si te vas moviendo por los directorios, sí que aparecerá al menos una parte del directorio donde te encuentres.

En cualquier momento si quieres saber en qué directorio te encuentras puedes escribir:

```pwd```

y aparecerá en nombre del directorio:

```/home/usuario```

## ¿Cómo me puedo mover por la estructura de directorios?

Aquí es necesario recordar que la estructura de unidades y directorios no es igual a la estructura de los sistemas Windows. En Linux o Mac todo cuelga del directorio raíz, que se simboliza con:

```/``` 

Los usuarios tienen permisos totales en su directorio home (donde usuario es el nombre del usuario):

```/home/usuario``` 

Incluso si el ordenador tiene más de una unidad, cada unidad estará representada como un directorio del directorio raíz. Para cambiar de directorio utilizaremos la instrucción:

```cd``` 

Por ejemplo, para ir al directorio /home/usuario/traducciones escribiremos:

```cd /home/usuario/traducciones``` 

Si queremos ir a un subdirectorio del que nos encontramos actualmente, únicamente será necesario escribir cd y el nombre del subdirectorio. Por ejemplo si estamos en el directorio traducciones y queremos ir a un subdirectorio que se llama economia, podremos escribir:

```cd economia``` 

Si queremos ir al directorio inmediatamente superior al que nos encontramos actualmente, simplemente tendremos que escribir:

```cd ..``` 

(¡Atención!,  entre el cd i .. es necesario que haya un espacio)

## Conocer el contenido de un directorio

Para saber qué hay en el directorio en el que nos encontramos podemos escribir:

```ls``` 

y se mostrarán todos los archivos y subdirectorios.

## Creación de directorios, copia, borrar directorios i archivos

Para crear un nuevo directorio por debajo de nuesta posición actual tenemos que escribir (si queremos que el directorio se llame medicina):

```mkdir medicina``` 

Si queremos borrar un directorio (que tiene que estar vacío):

```rmdir medicina``` 

para copiar archivos escribiremos:

```cp doc1.txt copia.txt``` 

(que copia el archivo doc1.txt al archivo copia.txt)

Para borrar un archivo haremos:

```rm copia.txt```

que borra el archivo copia.txt

## Comodines

En Unix se pueden utilizar los siguientes comodines (son los mismos que en MS-DOS):

* ```*``` (asterisco): que significa todo (uno o más caracteres)
* ```?``` (interrogante): que significa cualquier caracter

Por ejemplo:

```rm *.*```

o

```rm *```

Borra todo el contenido del directorio actual. ¡Mucho cuidado! ¡Se borran de verdad y no hay papelera de reciclaje!

```cp doc?.txt /home/usuario/traducciones/medicina```

Copiará todos los archivos que empiecen por doc y tengan un caracter más y extensión txt al directorio indicado.

## Estoy harto/a de escribir tanto

A primera vista podemos pensar que con Terminal escribiremos mucho, pero no es así, porque disponemos de una serie de funciones que nos ayudarán mucho:

* La tecla flecha arriba repite la última instrucción (y si la vamos pulsando irán apareciendo las instrucciones anteriores de la misma sesión)
* La tecla tabulador autocompleta, es decir, escribe automáticamente posibles terminaciones de lo que hemos empezado a escribir. En Terminal se autocompleta hasta que se puede, es decir, hasta que no queda ninguna opción. Si no autocompleta se puede pulsar dos veces el tabulador para que te muestre todas las opciones.
* Crtl+R realiza una búsqueda en el historial de comandos y recupera los comandos anteriores a partir de algunas pocas letras. Si existen diversas coincidencias, pulsando Ctrl+R se va avanzando entre los posibles comandos.

## No me puedo acordar de tantas instrucciones

Disponemos de muchos tutoriales y ayudas de Unix en Internet (un resumen de las instrucciones más utilizadas se puede encotrar aquí), y además, desde el propio Terminal podemos hacer:

* ```man``` seguido de la instrucción nos explicará con detalle la instrucción o programa.
* ```whatis``` seguido de la instrucción nos explicará de forma breve la instrucción o programa.
* ```apropos``` puede buscar instrucciones o programas a partir de ciertas palabras.

## Vídeo explicativo

Puedes ver una explicación de todas estas instrucciones en el siguiene [vídeo](https://youtu.be/9OECDDCvM68)
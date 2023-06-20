# Fundamentos del lenguaje PHP

## Herramientas

### Sandbox

[OnlinePHP](https://onlinephp.io/)

### Servidores

#### XAMPP

- [Descargar Xampp](https://sourceforge.net/projects/xampp/)
- [Tutorial Instalación Xampp](https://www.ionos.es/digitalguide/servidores/herramientas/instala-tu-servidor-local-xampp-en-unos-pocos-pasos/)

#### WAMP

- [Descargar WAMP](https://sourceforge.net/projects/wampserver/)

## IDEs

- [Notepad ++](https://notepad-plus-plus.org/downloads/)
- [Visual Studio](https://code.visualstudio.com/)

## Intro PHP

### ¿Etiqueta de cierre (?>) en archivos PHP?

Si un archivo es código PHP puro, es preferible omitir la etiqueta de cierre PHP al final del archivo. Esto evita que se añadan accidentalmente espacios en blanco o nuevas líneas después de la etiqueta de cierre PHP, lo que puede causar efectos no deseados porque PHP iniciará el almacenamiento en búfer de salida cuando no hay intención por parte del programador de enviar ninguna salida en ese punto del script.  

## Código

### PHP Version  

El método más sencillo para determinar la versión de PHP que se ejecuta en su sitio web es ejecutar un archivo PHP que contenga el siguiente código:  

``` php
<?php
echo 'PHP version: ' . phpversion();
```

Si se necesitan más detalles sobre la configuración de PHP, como información del sistema, fecha de compilación, API del servidor, información del archivo de configuración, etc., basta con ejecutar un archivo que contenga la función phpinfo():

``` php
<?php 
phpinfo();
```

### Hola mundo
``` php
<?php
// Imprimir el mensaje "!Hola Mundo!"
echo "!Hola Mundo!";
?>
```

``` php
<?php
$txt = "PHP";
echo "I love $txt!";
?>
```
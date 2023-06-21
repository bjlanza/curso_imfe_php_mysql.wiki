# Fundamentos del lenguaje PHP

## Cheatsheet

- [QuickRef](https://quickref.me/php)
- [Front Line PHP](https://front-line-php.com/cheat-sheet)

## Referencias Básicas

- [Manual](https://www.php.net/manual/es/)
- [Referencia del Lenguaje](https://www.php.net/manual/es/langref.php)
- [Wikipedia](https://es.wikipedia.org/wiki/PHP)

## Roadmaps

- [https://infinite.education/skillset/PHP_Developer](https://infinite.education/skillset/PHP_Developer)

## Cursos y Tutoriales Básicos

- [W3Schools - PHP](https://www.w3schools.com/PHP/php_install.asp)
- [Tutorials Republic - PHP](https://www.tutorialrepublic.com/php-tutorial/)
- [PHP Apprendice](https://phpapprentice.com/basics.html)

## Herramientas - Tools of the Trade

### Sandbox

[OnlinePHP](https://onlinephp.io/)

### Entornos de desarrollo local

#### XAMPP

- [Descargar Xampp](https://sourceforge.net/projects/xampp/)
- [Tutorial Instalación Xampp](https://www.ionos.es/digitalguide/servidores/herramientas/instala-tu-servidor-local-xampp-en-unos-pocos-pasos/)  
![image](https://github.com/bjlanza/php_mysql/assets/4384524/309d9147-8c41-4003-9e36-5b39e24255d7)


#### WAMP

- [Descargar WAMP](https://sourceforge.net/projects/wampserver/)

![image](https://github.com/bjlanza/php_mysql/assets/4384524/4fafd838-0351-4d22-9a22-b306e701bea0)

### Laragon

- [Descargar Laragon](https://laragon.org/download/)

## IDEs

- [Notepad ++](https://notepad-plus-plus.org/downloads/)
- [Visual Studio](https://code.visualstudio.com/)
  - [Ext PHP DevSense](https://marketplace.visualstudio.com/items?itemName=DEVSENSE.phptools-vscode)
  - [Spanish Language Pack for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=MS-CEINTL.vscode-language-pack-es)
  - [Temas de Colores](https://devblogs.microsoft.com/visualstudio/custom-themes/)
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

### Uso de una Variable

``` php
<?php
$txt = "PHP";
echo "I love $txt!";
?>
```

### Documento HMTL

``` html
<!DOCTYPE html>
<html>
<body>

<?php
echo "¡ Mi Primer Script PHP !";
?>

</body>
</html>

```

## Repositorios

- [https://github.com/odan/learn-php](https://github.com/odan/learn-php)
- [https://github.com/ziadoz/awesome-php](https://github.com/ziadoz/awesome-php)
- [https://github.com/uhub/awesome-php](https://github.com/uhub/awesome-php)

## Enlaces del día de hoy

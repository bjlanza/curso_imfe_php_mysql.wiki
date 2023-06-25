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

## Preparación Entrevistas
-  [https://www.edureka.co/blog/interview-questions/php-interview-questions/](https://www.edureka.co/blog/interview-questions/php-interview-questions/)
- [https://www.testgorilla.com/blog/php-interview-questions/](https://www.testgorilla.com/blog/php-interview-questions/)
- [https://www.indeed.com/career-advice/interviewing/php-interview-questions](https://www.indeed.com/career-advice/interviewing/php-interview-questions)

## Herramientas - Tools of the Trade

### Sandbox

[OnlinePHP](https://onlinephp.io/)

### Entornos de desarrollo local

#### XAMPP

- [Descargar Xampp](https://sourceforge.net/projects/xampp/)
- [Tutorial Instalación Xampp](https://www.ionos.es/digitalguide/servidores/herramientas/instala-tu-servidor-local-xampp-en-unos-pocos-pasos/)  
![image](https://github.com/bjlanza/php_mysql/assets/4384524/309d9147-8c41-4003-9e36-5b39e24255d7)

##### Cambiar Puerto 

Abre el Panel de Control de XAMPP y detén el servicio de Apache si está en ejecución.  
Haz clic en el botón **“Config”** junto al módulo de Apache y selecciona **“httpd.conf”** en el menú desplegable para abrir el archivo de configuración de Apache en un editor de texto.  

![image](https://github.com/bjlanza/php_mysql/assets/4384524/b90658da-311f-431d-ad56-388334c12a17)


Busca la línea que dice **“Listen 80”** y cámbiala por “Listen [nuevo número de puerto]”. Por ejemplo, si quieres cambiar el puerto a 8080, cambia la línea por “Listen 8080”.  

``` console
#
# Listen: Allows you to bind Apache to specific IP addresses and/or
# ports, instead of the default. See also the <VirtualHost>
# directive.
#
# Change this to Listen on specific IP addresses as shown below to 
# prevent Apache from glomming onto all bound IP addresses.
#
#Listen 12.34.56.78:80
Listen 8080
```

Guarda los cambios en el archivo y cierra el editor de texto.  
Vuelve al Panel de Control de XAMPP y reinicia el servicio de Apache.  
Una vez que hayas cambiado el puerto utilizado por Apache en XAMPP, deberás utilizar el nuevo número de puerto al acceder a tu sitio web localmente.  

![image](https://github.com/bjlanza/php_mysql/assets/4384524/74fcfcff-5908-4d26-bbba-d1dd83bc2d0e)

Por ejemplo, si cambiaste el puerto a 8080, deberás escribir `http://localhost:8080` en la barra de direcciones de tu navegador web para acceder a tu sitio web.  

Puede que necesites también hacerlo con el fichero **“httpd-ssl.conf”** y el puerto **443**.  

##### Problemas al cerrar el Panel de control

` Exception EAccessViolation in module xampp-control.exe at 0025B2AE.
  Access violation at address 0065B2AE in module 'xampp-controle.exe'.
  Read of address 00000042.`  

Antes de ejecutar XAMPP, ir a la carpeta `C:\xampp`, buscar el programa `xampp-control.exe`, click boton derecho, ir a Propiedades, ir a la pestaña de `Compatibilidad`, y marcar la opción ** Ejecutar como Administrador** Aplicar.  

[YouTube - Video Explicativo Ejecutar como Administrador XAMPP Panel de Control](https://www.youtube.com/watch?v=kH_BxxwVZkI)

##### HtDocs en MacOS

- [https://stackoverflow.com/questions/45518021/where-to-find-htdocs-in-xampp-mac](https://stackoverflow.com/questions/45518021/where-to-find-htdocs-in-xampp-mac)

#### WAMP

- [Descargar WAMP](https://sourceforge.net/projects/wampserver/)

![image](https://github.com/bjlanza/php_mysql/assets/4384524/4fafd838-0351-4d22-9a22-b306e701bea0)

### Laragon

- [Descargar Laragon](https://laragon.org/download/)
- [Guía Instalación Laragon Windows (Inglés)](https://medium.com/@arunov/how-to-install-laragon-on-windows-a-step-by-step-guide-e24d5b4f9138)

Compruebar que se ha instalado **phpMyAdmin** yendo a `Menu/Tools/Quick Add/phpMyAdmin`.  

También puede descomprimir **phpMyAdmin** en la ruta `laragon\etc\apps\phpMyAdmin`.  

#### Artículos Lagaron

- [https://pravnkay.medium.com/how-i-develop-locally-laragon-7080c2b134e2](https://pravnkay.medium.com/how-i-develop-locally-laragon-7080c2b134e2)
- [https://youngmayor.medium.com/getting-started-with-php-mysql-and-laragon-9ad5e38b8ba3](https://youngmayor.medium.com/getting-started-with-php-mysql-and-laragon-9ad5e38b8ba3)
- [https://laragon.org/docs/easy-to-use.html](https://laragon.org/docs/easy-to-use.html)
- [https://medium.com/ariel-mejia-dev/laragon-setup-series-part-6-add-nodejs-and-yarn-c364e4dae94a](https://medium.com/ariel-mejia-dev/laragon-setup-series-part-6-add-nodejs-and-yarn-c364e4dae94a)
- [https://rajkhaan.medium.com/laragon-the-best-alternative-of-the-xampp-server-b0444720b8b6](https://rajkhaan.medium.com/laragon-the-best-alternative-of-the-xampp-server-b0444720b8b6)
- [https://medium.com/@Positive.Zahid/change-edit-create-virtualhost-for-any-folder-on-laragon-b7a5fd116406](https://medium.com/@Positive.Zahid/change-edit-create-virtualhost-for-any-folder-on-laragon-b7a5fd116406)
- [https://medium.com/@omobadesanya/installing-and-getting-laravel-working-on-windows-in-few-steps-using-laragon-ad74da0d1e37](https://medium.com/@omobadesanya/installing-and-getting-laravel-working-on-windows-in-few-steps-using-laragon-ad74da0d1e37)


## IDEs

- [Notepad ++](https://notepad-plus-plus.org/downloads/)
- [Visual Studio](https://code.visualstudio.com/)
  - [Ext PHP DevSense](https://marketplace.visualstudio.com/items?itemName=DEVSENSE.phptools-vscode)
  - [Spanish Language Pack for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=MS-CEINTL.vscode-language-pack-es)
  - [Temas de Colores](https://devblogs.microsoft.com/visualstudio/custom-themes/)

## Intro PHP

### ¿Etiqueta de cierre (?>) en archivos PHP?

Si un archivo es código PHP puro, es preferible omitir la etiqueta de cierre PHP al final del archivo. Esto evita que se añadan accidentalmente espacios en blanco o nuevas líneas después de la etiqueta de cierre PHP, lo que puede causar efectos no deseados porque PHP iniciará el almacenamiento en búfer de salida cuando no hay intención por parte del programador de enviar ninguna salida en ese punto del script.  

## Extensiones de Archivo

Extensiones de archivo y etiquetas Para que el servidor identifique los archivos y scripts PHP, es necesario guardar el archivo con la extensión *".php"*. Las extensiones de archivo PHP más antiguas incluyen _.phtml_
- .php3
- .php4
- .php5
- .phps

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

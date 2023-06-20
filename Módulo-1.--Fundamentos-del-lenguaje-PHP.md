# Fundamentos del lenguaje PHP

## Sandbox

[OnlinePHP](https://onlinephp.io/)

## ¿Etiqueta de cierre (?>) en archivos PHP?

Si un archivo es código PHP puro, es preferible omitir la etiqueta de cierre PHP al final del archivo. Esto evita que se añadan accidentalmente espacios en blanco o nuevas líneas después de la etiqueta de cierre PHP, lo que puede causar efectos no deseados porque PHP iniciará el almacenamiento en búfer de salida cuando no hay intención por parte del programador de enviar ninguna salida en ese punto del script.  

## Código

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
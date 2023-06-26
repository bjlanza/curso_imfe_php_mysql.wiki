# Módulo 3

## Operadores

- [Manual PHP - Operadores en PHP](https://www.php.net/manual/es/language.operators.php) 
- [Manual de PHP - Operadores Lógicos](https://www.php.net/manual/es/language.operators.logical.php)

## Estructuras de Control

### Bucles While


``` php
<?php

// Código PHP de un bucle While
$num = 2;

while ($num < 12) {
	$num += 2;
	echo $num, "\n";
}

?>
```

## Recursos educativos:  
- [https://www.php.net/manual/es/language.control-structures.php](https://www.php.net/manual/es/language.control-structures.php)
- [https://aulab.es/articulos-guias-avanzadas/32/secuencia-seleccion-e-iteracion-en-php](https://aulab.es/articulos-guias-avanzadas/32/secuencia-seleccion-e-iteracion-en-php)
- [https://www.w3schools.com/php/php_if_else.asp](https://www.w3schools.com/php/php_if_else.asp)
- [https://es.wikibooks.org/wiki/Programaci%C3%B3n_en_PHP/Operadores](https://es.wikibooks.org/wiki/Programaci%C3%B3n_en_PHP/Operadores)
- [https://desarrolloweb.com/manuales/manual-php.html#subtitle22](https://desarrolloweb.com/manuales/manual-php.html#subtitle22)
- [https://www.geeksforgeeks.org/php-decision-making/?ref=lbp](https://www.geeksforgeeks.org/php-decision-making/?ref=lbp)
- [https://www.guru99.com/control-structures-and-loops.html](https://www.guru99.com/control-structures-and-loops.html)
- [https://www.guru99.com/php-loop.html](https://www.guru99.com/php-loop.html)
- [https://www.geeksforgeeks.org/php-loops/](https://www.geeksforgeeks.org/php-loops/)

### Flujogramas

- [Wikipedia - Diagrama de Flujo](https://es.wikipedia.org/wiki/Diagrama_de_flujo)
- [Símbolos comunes de Diagrama de Flujo](https://www.lucidchart.com/pages/es/simbolos-comunes-de-los-diagramas-de-flujo)

### Operador Ternario

- [Wikipedia - Operador Ternario](https://es.wikipedia.org/wiki/Operador_ternario)

``` php
<?php
    
$edad = 8;
$tipo = $edad >= 18 ? "adulto" : "menor";
echo $tipo;

?>
```


## Ejemplos Códigos

### Obtener y cambiar la zona horaria del servidor.
``` php
<!DOCTYPE html>
<html>
<body>

<?php

date_default_timezone_set('Europe/Madrid'); // Establecer la zona horaria de Madrid, España

$timezone = date_default_timezone_get();

echo "La zona horaria actual es: " . $timezone ."<br>";
$serverTime = date("H:i:s"); // Obtener la hora del servidor Apache
echo "La hora del servidor Apache es: " . $serverTime;

?>

</body>
```

``` php
<!DOCTYPE html>
<html>

<body >
<center>

<div style="color: Aqua; background-color: Black; font-size: 20px; padding: 10px;
display: inline-block; text-align: center;" >
<?php

$t= date("h");
echo"<p> The hour of the server is $t<p>" ;

if($t<10){
echo("Buenos días");

}

else if($t<20){
echo("Buenas tardes");
}

else{
echo("Buenas noches");
}

?>
</div>
</body>
</html>
```

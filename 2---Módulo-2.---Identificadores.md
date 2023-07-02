# Módulo 2 - Identificadores

![image](https://github.com/bjlanza/curso_imfe_php_mysql/assets/4384524/c1b5f7f7-46b5-4535-a921-af509f9935da)

## Guía de estilo del código

La comunidad PHP es grande y diversa, compuesta por innumerables bibliotecas, frameworks y componentes. Es habitual que los desarrolladores de PHP seleccionen varios de ellos y los combinen en un único proyecto. Es importante que el código PHP se adhiera (tanto como sea posible) a un estilo de código común para facilitar a los desarrolladores la mezcla y combinación de varias bibliotecas para sus proyectos.  

El [Grupo de Interoperabilidad del Framework](https://www.php-fig.org/) ha propuesto y aprobado una serie de recomendaciones de estilo. No todas ellas están relacionadas con el estilo del código, pero las que sí lo están son PSR-1, PSR-12, PSR-4 y PER Coding Style. Estas recomendaciones no son más que un conjunto de reglas que muchos proyectos como Drupal, Zend, Symfony, Laravel, CakePHP, phpBB, AWS SDK, FuelPHP, Lithium, etc. están adoptando. Puedes utilizarlos para tus propios proyectos, o seguir utilizando tu propio estilo personal.  

Idealmente, se debería escribir código PHP que se adhiera a un estándar conocido. Esto podría ser cualquier combinación de PSRs, o uno de los estándares de codificación hechos por PEAR o Zend. Esto significa que otros desarrolladores pueden leer y trabajar fácilmente con su código, y las aplicaciones que implementan los componentes pueden tener consistencia incluso cuando se trabaja con gran cantidad de código de terceros.  

- [Leer sobre PSR-1](https://www.php-fig.org/psr/psr-1/)
- [Leer sobre PSR-12](https://www.php-fig.org/psr/psr-12/)
- [Leer sobre PSR-4](https://www.php-fig.org/psr/psr-4/)
- [Leer sobre PER Coding Style](https://www.php-fig.org/per/coding-style/)
- [Leer sobre PEAR Coding Standards](https://pear.php.net/manual/en/standards.php)
- [Leer sobre Symfony Coding Standards](https://symfony.com/doc/current/contributing/code/standards.html)

## Comentarios

Los comentarios en PHP son muy similar a los comentarios en C, C++ y Perl. Permite comentarios de una sola línea (de dos formas) y comentarios multilíneas.

Los comentarios son escrituras fueras de la programación, lo que significa que el intérprete de PHP no ejecuta nada sobre esas líneas, las cuales tienen como única utilidad especificar al programador en turno ciertas instrucciones, anotaciones o notas mentales de quien hizo el código.

Las etiquetas para comentarios en php son: "//", "#", /*....*/  
Ejemplo:

```php
<?php

// Comentario de una linea, la siguiente linea es interpretada como código de programación
echo 'Linea de código';
# Comentario de una linea, tiene la misma utilidad que "//". (Estilo Perl)
echo 'Linea de código';
/* Comentario multilínea
es capaz de abarcar muchas líneas,
posee una etiqueta de apertura y otra de cierre */
echo 'Linea de código';

```

## Variables

- [Manual PHP - Variables](https://www.php.net/manual/es/language.variables.basics.php)  

Las variables en un programa se utilizan para almacenar algunos valores o datos que pueden ser utilizados posteriormente en un programa. Las variables son también como contenedores que almacenan valores de caracteres, valores numéricos, direcciones de memoria y cadenas. PHP tiene su propia forma de declarar y almacenar variables.  
 
Hay algunas reglas, que necesitan ser seguidas y hechos que necesitan ser tenidos en mente mientras se trata con variables en PHP:  

- Cualquier variable declarada en PHP debe comenzar con un signo de dólar ($), seguido del nombre de la variable.
Una variable puede tener nombres largos descriptivos (como $factorial, $num_impares) o nombres cortos (como $n o $f o $x)
- Un nombre de variable sólo puede contener caracteres alfanuméricos y guiones bajos (es decir, 'a-z', 'A-Z', '0-9, y '_') en su nombre. Tampoco puede empezar por un número.
- Una constante se utiliza como variable para un valor simple que no puede modificarse. También distingue entre mayúsculas y minúsculas.
- La asignación de variables se realiza con el operador de asignación, "igual a (=)". Los nombres de las variables están a la izquierda de igual y la expresión o valores están a la derecha del operador de asignación '='.
- Hay que tener en cuenta que los nombres de las variables en PHP deben empezar con una letra o guión bajo y sin números.
- PHP es un lenguaje de tipado débil, y no se requiere declarar los tipos de datos de las variables, sino que PHP lo asume automáticamente analizando los valores. Lo mismo ocurre durante la conversión. No se declaran las variables antes de usarlas. PHP convierte automáticamente los tipos de un tipo a otro siempre que se requiera.
- Las variables PHP distinguen entre mayúsculas y minúsculas, es decir, $suma y $SUMA son tratadas de forma diferente.

### Sensibilidad a mayúsculas y minúsculas

Las variables se pueden nombrar con guiones bajos o con mayúsculas y minúsculas, pero hay que tener en cuenta que los nombres de las variables son sensibles a mayúsculas y minúsculas, lo que significa que una variable llamada $nombre es diferente de $Nombre. Estas dos variables con caracteres diferentes pueden contener cada una un valor único.  

Es muy recomendable seguir una práctica estándar al nombrar las variables. Generalmente se usan todas las letras minúsculas con guiones bajos como $my_name, pero es estándar en la industria el uso de camel case como $myName. Por coherencia, es mejor mantener a lo largo del desarrollo la decisión tomada.  

### Tipado Débil

- [Dev.To - Tipos de Tipado en Programación](https://dev.to/leolas95/tipado-estatico-y-dinamico-tipado-fuerte-y-debil-133n)
- [Parzibyte - Diferencias Tipado Débil - Tipado Fuerte](https://parzibyte.me/blog/2017/10/13/tipado-debil-tipado-fuerte-diferencias-explicacion/)

### Tipos de Datos
Aquí hay una lista de todos los tipos de datos disponibles y ejemplos al crear variables en PHP:  

- **bool:** valores booleanos, que devuelven verdadero o falso.
- **int:** números enteros sin decimales.
- **float:** números de punto flotante que contienen decimales.
- **string:** cadenas de texto que contienen caracteres alfanuméricos.
- **array:** nodos de datos asignados con índices, o posiciones dentro del array contenido.
- **object:** datos que contienen pares clave/valor.
- **null:** sin valor asignado
- **resources:** (como conexiones a bases de datos)

### Determinar si una variable está definida y no es NULL

Se utiliza la función `isset`

```php
<?php

$var = '';

// Esto evaluará a TRUE así que el texto se imprimirá.
if (isset($var)) {
    echo "Esta variable está definida, así que se imprimirá";
}
```

- [Manual PHP - isset](https://www.php.net/manual/es/function.isset.php)

### VarDump

- [Manual PHP - vardump](https://www.phptutorial.net/php-tutorial/php-var_dump/)
- [W3School - Ejercicios Var Dump](https://www.w3schools.com/PHP/func_var_var_dump.asp)


## Arrays

### Arrays Asociativos

```php
<?php
// Crear un array asociativo multidimensional
$empleados = array(
    "empleado1" => array(
        "nombre" => "Juan",
        "edad" => 30,
        "puesto" => "Gerente"
    ),
    "empleado2" => array(
        "nombre" => "María",
        "edad" => 25,
        "puesto" => "Analista"
    ),
    "empleado3" => array(
        "nombre" => "Pedro",
        "edad" => 28,
        "puesto" => "Desarrollador"
    )
);

// Acceder a los valores del array
echo $empleados["empleado1"]["nombre"]; // Imprime "Juan"
echo $empleados["empleado2"]["edad"]; // Imprime 25
echo $empleados["empleado3"]["puesto"]; // Imprime "Desarrollador"

// Modificar valores del array
$empleados["empleado2"]["puesto"] = "Diseñador";
$empleados["empleado3"]["edad"] = 30;

// Agregar un nuevo empleado
$empleados["empleado4"] = array(
    "nombre" => "Laura",
    "edad" => 35,
    "puesto" => "Contadora"
);

// Recorrer el array con un bucle foreach
foreach ($empleados as $empleado => $detalles) {
    echo "Empleado: $empleado<br>";
    echo "Nombre: " . $detalles["nombre"] . "<br>";
    echo "Edad: " . $detalles["edad"] . "<br>";
    echo "Puesto: " . $detalles["puesto"] . "<br><br>";
}
```

## Identificadores

### Reglas a la hora de definir identificadores

1. Un identificador **DEBE** empezar por una letra o un signo `_`.  
2. Un identificador **NO** puede tener el mismo nombre que una palabra reservada.  
3. Un identificador **NO** puede tener espacios en blanco.  
4. Después de que un identificador empiece por `_`, puede tener cualquier cantidad de letras, líneas o números.  

[Lista de Palabras reservadas en PHP](https://www.php.net/manual/es/reserved.keywords.php)  

Ejemplo

```php
Este_identificador_es_valido
_este_tambien_es_correcto
esteEsCamelCase
laCiudadDeMalagaEsMaravillosa
```

Ejemplos inválidos son:

```php
Este es un identificador // contiene espacios
123_Identificador_inválido // empieza con números
PHP_VERSION // éste es inválido ya que **YA** existe (es una constante pre-definida)
```

## Code

``` html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport"
        content="width=device-width, user-scalable=no, initial-scale=1.0, maximum-scale=1.0, minimum-scale=1.0">
  <meta http-equiv="X-UA-Compatible" content="ie=edge">
  <title>Curso PHP MySQL - 1</title>
</head>
<body>
<h1>Hola Mundo</h1>
<!--Echo HTML tags-->

<?php
echo "¡ Hola Mundo PHP !";
?>
</body>
</html>
```
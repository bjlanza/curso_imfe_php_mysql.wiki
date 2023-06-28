# Conceptos de PHP Web

## Las superglobales
Las superglobales en PHP son variables predefinidas que están disponibles en todos los ámbitos de un script PHP. Estas variables se denominan "superglobales" porque están siempre accesibles, sin importar el alcance o el contexto en el que se utilicen. Esto significa que se pueden acceder a ellas desde cualquier función, clase o archivo dentro de un script PHP sin tener que pasarlas como argumentos o utilizar la palabra clave `global`.  

Se utilizan para acceder a información útil y realizar tareas comunes. A continuación, se muestran algunas de las superglobales más utilizadas:  

- `$_GET`: Contiene los parámetros de la URL enviados a través del método GET.
- `$_POST`: Contiene los datos enviados a través del método POST desde un formulario HTML.
- `$_REQUEST`: Contiene tanto los datos enviados por GET como los enviados por POST.
- `$_SESSION`: Almacena y recupera variables de sesión, que permiten mantener información persistente entre diferentes páginas o visitas del mismo usuario.
- `$_COOKIE`: Permite leer y establecer cookies, que son pequeñas piezas de datos almacenadas en el lado del cliente.
- `$_SERVER`: Proporciona información sobre el entorno del servidor y la solicitud HTTP recibida.
- `$_FILES`: Contiene información sobre los archivos subidos a través de un formulario HTML mediante el método POST.
- `$_ENV`: Contiene variables de entorno definidas en el sistema operativo.

Se utilizan ampliamente en el desarrollo web para obtener y manipular datos enviados por el cliente, almacenar información del usuario, trabajar con archivos y acceder a datos del servidor. Al utilizar las Superglobales, se puede acceder fácilmente a la información necesaria sin tener que preocuparse por el ámbito o el contexto en el que se encuentre la lógica del programa.


## Métodos HTTP - GET POST

- [https://developer.mozilla.org/es/docs/Web/HTTP/Methods](https://developer.mozilla.org/es/docs/Web/HTTP/Methods)
- [https://www.freecodecamp.org/news/http-request-methods-explained/](https://www.freecodecamp.org/news/http-request-methods-explained/)
- [https://www.w3schools.com/tags/ref_httpmethods.asp](https://www.w3schools.com/tags/ref_httpmethods.asp)

## Ejemplos Código

### Origen y Destino

Fichero `origen.html`
```php
<html>
  <head>
    <title>origen.html</title>
  </head>
  <body>
    <a
      href="destino.php?saludo=hola Caracola&texto=Esto es una variable texto&comentario=Esto es un comentario"
      >Paso variables saludo y texto a la página destino.php</a
    >
  </body>
</html>
```

Fichero `destino.php`
```php
<HTML>
<HEAD>
<TITLE>destino.php</TITLE>
</HEAD>
<BODY>

  Variable "saludo": <?php echo $_GET["saludo"]; ?> 
  <br>
  Variable "texto" <?php echo $_GET["texto"]; ?>
  <br>
  Variable "text" <?php echo $_GET["comentario"]; ?>

</BODY>
</HTML>
```

### Ejemplo Parámetros Get

Fichero `get.php`
```php
<!DOCTYPE html>
<html>
<body>

<?php
echo '¡Hola ' . htmlspecialchars($_GET["nombre"]) . '!';
?>

</body>
</html>
```
Ejemplo de uso con `http://localhost/php/get.php?nombre=Malaga`


### Ejemplo Formulario POST con Checkbox como booleano.

`form_check.html`
```html

<!DOCTYPE html>
<html lang="es">
  <head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <title>Formulario de Registro</title>
  </head>
  <body>
    <h1>Formulario de Registro</h1>
    <form action="procesar_formulario.php" method="post">
      <label for="nombre">Nombre:</label>
      <input type="text" id="nombre" name="nombre" required />
      <br /><br />

      <label for="apellidos">Apellidos:</label>
      <input type="text" id="apellidos" name="apellidos" required />
      <br /><br />

      <label for="musica">Música favorita:</label>
      <select id="musica" name="musica">
        <option value="rock">Rock</option>
        <option value="pop">Pop</option>
        <option value="electrónica">Electrónica</option>
      </select>
      <br /><br />

      <label for="instrumento">¿Toca algún instrumento?:</label>
      <input type="checkbox" id="instrumento" name="instrumento" />
      <br /><br />

      <input type="submit" value="Enviar" />
    </form>
  </body>
</html>
```

`form_check.html`
```php
<!DOCTYPE html>
<html lang="es">
<head>
<meta http-equiv="Content-Type" 
      content="text/html; charset=utf-8">
<title>Procesar Formulario</title>
</head>
<body>
    <h1>Datos del formulario</h1>
    <?php
        if ($_SERVER["REQUEST_METHOD"] == "POST") {
            $nombre = $_POST["nombre"];
            $apellidos = $_POST["apellidos"];
            $musica = $_POST["musica"];
            $instrumento = isset($_POST["instrumento"]) ? "Sí" : "No";
            
            echo "<p><strong>Nombre:</strong> $nombre</p>";
            echo "<p><strong>Apellidos:</strong> $apellidos</p>";
            echo "<p><strong>Música favorita:</strong> $musica</p>";
            echo "<p><strong>¿Toca algún instrumento?:</strong> $instrumento</p>";
        }
    ?>
</body>
</html>

```
## Recursos Educativos

- [https://desarrolloweb.com/articulos/317.php](https://desarrolloweb.com/articulos/317.php)
- [https://www.guru99.com/php-forms-handling.html](https://www.guru99.com/php-forms-handling.html)
- [https://www.php.net/manual/es/reserved.variables.php](https://www.php.net/manual/es/reserved.variables.php)
- [https://www.php.net/manual/es/language.variables.external.php](https://www.php.net/manual/es/language.variables.external.php)
- [https://www.php.net/manual/es/tutorial.forms.php](https://www.php.net/manual/es/tutorial.forms.php)
- [https://informaticapc.com/tutorial-php/formularios.php](https://informaticapc.com/tutorial-php/formularios.php)
- [https://informaticapc.com/tutorial-php/cookies.php](https://informaticapc.com/tutorial-php/cookies.php)
- [https://oregoom.com/php/formularios/](https://oregoom.com/php/formularios/)
- [https://diego.com.es/formularios-en-php](https://diego.com.es/formularios-en-php)
- [https://tutorialphp.net/procesado-de-formularios-con-php-7/recuperar-datos-en-metodos-get-y-post/](https://tutorialphp.net/procesado-de-formularios-con-php-7/recuperar-datos-en-metodos-get-y-post/)
- [https://www.w3schools.com/pHP//php_forms.asp](https://www.w3schools.com/pHP//php_forms.asp)
- [https://www.phptutorial.net/php-tutorial/php-form/](https://www.phptutorial.net/php-tutorial/php-form/)
- [https://www.tutorialrepublic.com/php-tutorial/php-form-handling.php](https://www.tutorialrepublic.com/php-tutorial/php-form-handling.php)
- [https://www.geeksforgeeks.org/php-superglobals/](https://www.geeksforgeeks.org/php-superglobals/)
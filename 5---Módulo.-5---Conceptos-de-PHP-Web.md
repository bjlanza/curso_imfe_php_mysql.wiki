# Conceptos de PHP Web

![image](https://github.com/bjlanza/curso_imfe_php_mysql/assets/4384524/c1b5f7f7-46b5-4535-a921-af509f9935da)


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
### Formulario Emilio

`formulario.html`

``` html
<!DOCTYPE html>
<html lang="es">
  <head>
    <h1
      style="
        text-align: center;
        background-color: cadetblue;
        margin: 0;
        padding: 20px;
      "
    >
      Formulario
    </h1>
    <title>Formulario Emilio</title>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <link
      rel="stylesheet"
      href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/css/bootstrap.min.css"
    />
  </head>
  <body>
    <div class="container" style="background-color: #f5f5f5; padding: 20px">
      <form action="procesamientoform.php" method="POST" class="form-group">
        <div class="row justify-content-center">
          <div class="col-md-3">
            <label for="Nombre">Nombre:</label>
            <input type="text" class="form-control" name="nombre" />
          </div>
        </div>

        <br /><br />

        <div class="row justify-content-center">
          <div class="col-md-3">
            <label for="Apellido">Apellido:</label>
            <input type="text" class="form-control" name="apellido" />
          </div>
        </div>

        <br /><br />

        <div class="row justify-content-center">
          <div class="col-md-3">
            <label for="Correo">Correo Electrónico:</label>
            <input type="text" class="form-control" name="correo" />
          </div>
        </div>

        <br /><br />

        <div class="row justify-content-center">
          <div class="col-md-3">
            <label for="Genero_literario">Género literario favorito:</label>
            <select
              id="Genero_literario"
              class="form-control"
              name="genero"
              style="text-align: center"
            >
              <option value="" selected disabled>Seleccione un género</option>
              <option value="Fantasía">Fantasía</option>
              <option value="Terror">Terror</option>
              <option value="Misterio">Misterio</option>
              <option value="Ciencia Ficción">Ciencia Ficción</option>
              <option value="Educativo">Educativo</option>
              <option value="Poesía">Poesía</option>
            </select>
          </div>
        </div>
        <br />
        <br />
        <div class="row justify-content-center">
          <div class="col-md-3">
            <input
              type="submit"
              value="Enviar"
              class="btn btn-secondary d-block mx-auto"
            />
          </div>
        </div>
      </form>
    </div>
    <script
      src="https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/js/bootstrap.bundle.min.js"
      integrity="sha384-MrcW6ZMFYlzcLA8Nl+NtUVF0sA7MsXsP1UyJoMp4YLEuNSfAP+JcXn/tWtIaxVXM"
      crossorigin="anonymous"
    ></script>
  </body>
</html>
```
`procesamientoform.php`


``` php
<!DOCTYPE html>
<html>
<head>
<title>ProcesamientoForm</title>
    <link
      rel="stylesheet"
      href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/css/bootstrap.min.css"
    />
    <style>
.container {
    background-color: #f5f5f5;
    padding: 50px;
    margin-top: 150px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    font-size: 20px;
}
</style>
</head>
<body style="background-color: cadetblue  ">
<div class="container">
    
    <?php
    $nombre = $_POST["nombre"];
    $apellido = $_POST["apellido"];
    $correo = $_POST["correo"];
    $genero = $_POST["genero"];
    echo "Tu nombre es: $nombre <br>";
    echo "Tu apellido es: $apellido <br>";
    echo "Tu correo electrónico es: $correo <br>";
    echo "Tu género literario favorito es: $genero <br>";
?>

Gracias, que tengas un buen día 


</div>
<script
      src="https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/js/bootstrap.bundle.min.js"
      integrity="sha384-MrcW6ZMFYlzcLA8Nl+NtUVF0sA7MsXsP1UyJoMp4YLEuNSfAP+JcXn/tWtIaxVXM"
      crossorigin="anonymous"
    ></script></body>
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
# Conceptos de PHP Web

## Los superglobales
Los superglobales en PHP son variables predefinidas que están disponibles en todos los ámbitos de un script PHP. Estas variables se denominan "superglobales" porque están siempre accesibles, sin importar el alcance o el contexto en el que se utilicen. Esto significa que se pueden acceder a ellas desde cualquier función, clase o archivo dentro de un script PHP sin tener que pasarlas como argumentos o utilizar la palabra clave `global`.  

PHP tiene varios superglobales incorporados que se utilizan para acceder a información útil y realizar tareas comunes. A continuación, se muestran algunos de los superglobales más utilizados:  

- `$_GET`: Contiene los parámetros de la URL enviados a través del método GET.
- `$_POST`: Contiene los datos enviados a través del método POST desde un formulario HTML.
- `$_REQUEST`: Contiene tanto los datos enviados por GET como los enviados por POST.
- `$_SESSION`: Almacena y recupera variables de sesión, que permiten mantener información persistente entre diferentes páginas o visitas del mismo usuario.
- `$_COOKIE`: Permite leer y establecer cookies, que son pequeñas piezas de datos almacenadas en el lado del cliente.
- `$_SERVER`: Proporciona información sobre el entorno del servidor y la solicitud HTTP recibida.
- `$_FILES`: Contiene información sobre los archivos subidos a través de un formulario HTML mediante el método POST.
- `$_ENV`: Contiene variables de entorno definidas en el sistema operativo.

Estos superglobales se utilizan ampliamente en el desarrollo web para obtener y manipular datos enviados por el cliente, almacenar información del usuario, trabajar con archivos y acceder a datos del servidor. Al utilizar los superglobales, puedes acceder fácilmente a la información necesaria sin tener que preocuparte por el ámbito o el contexto en el que te encuentres.
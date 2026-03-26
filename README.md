<<<<<<< HEAD
# Mi-Api
Trabajo Servicio web
=======
Mi-API REST de Usuarios
Descripción

API REST desarrollada con Node.js y Express que permite gestionar usuarios (CRUD) con autenticación mediante API Key.

Instalación
git clone <git@github.com:Mauroquin/Mi-Api.git>
cd mi-api
npm install

Ejecución
node index.js

El servidor se ejecuta en:
http://localhost:3000

Autenticación

Todas las peticiones requieren el siguiente header:
x-api-key: mi-clave-secreta-2024
Si no se envía, el servidor responde:
401 Unauthorized

Endpoints
Método	    Ruta	           Descripción
GET	       /usuarios	       Listar todos
GET	       /usuarios/	       Obtener usuario por ID
POST	   /usuarios	       Crear usuario
PUT	       /usuarios/	       Actualizar usuario
DELETE	   /usuarios/	       Eliminar usuario
GET	       /usuarios?rol=X	   Filtrar por rol


Ejemplo de petición POST
{
  "nombre": "Carlos Lopez",
  "email": "carlos@gmail.com",
  "rol": "admin"
}

Manejo de errores

La API devuelve errores en formato JSON:

{
  "error": "Mensaje de error",
  "codigo": 400
}


Persistencia de datos

Los datos se almacenan en el archivo:
data/usuarios.json
Esto permite que los datos no se pierdan al reiniciar el servidor.

En este proyecto se usa:

fs.readFileSync()
fs.writeFileSync()

Son métodos síncronos → bloquean el servidor mientras leen/escriben.

Hecho por Jose Mauricio Quintero Lopez# Mi-Api
>>>>>>> b12563b (Primer commit API REST)

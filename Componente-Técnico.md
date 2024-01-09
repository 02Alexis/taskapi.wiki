# Generalidades

* [Nestjs: ](https://docs.nestjs.com/) Framework con el que se construllo el back-end.
* [Mongo DB Atlas: ](https://www.mongodb.com/atlas/database) DB para almacenar la informacion de los usuarios, publicaciones y comentarios.
* [Thunder client: ](https://www.thunderclient.com/) Extención de VS Code para hacer solicitudes HTTP a nuestra API.

## Pruebas de API y Configuración de la Base de Datos

### Utilizando Thunder Client
Para realizar solicitudes HTTP a nuestra API, recomiendo utilizar la extensión **Thunder Client** en Visual Studio Code. Sin embargo, también puedes optar por otras herramientas como Postman o Eclipse para realizar peticiones HTTP.

![image](https://github.com/02Alexis/taskapi/assets/99287560/a7b28bbf-bd2d-4956-81bd-18d0b693ab8f)

### URL de la Base de Datos en NestJS
La URL de la base de datos que utilizaremos es: `http://localhost:3000/api/task`.

# Creación de Tareas

Para crear una tarea, sigue estos pasos:

1. Abre Thunder Client y haz clic en el botón `New Request`.
2. Selecciona el método **POST** y utiliza la URL `http://localhost:3000/api/task`.
3. En la sección `Body`, envía los siguientes datos como una cadena JSON para crear una publicación:

```json
{
  "title": "new task",
  "description": "estudiar nuevas herramientas tecnologicas"
}
```
Haz clic en el botón `Send`
![image](https://github.com/02Alexis/taskapi/assets/99287560/35f4f797-0866-49d5-a079-1b706962922d)

# Obtener Tareas

Para obtener todas las tareas que tengas en tu DB, sigue estos pasos:

1. Abre Thunder Client y haz clic en el botón `New Request`.
2. Selecciona el método **GET** y utiliza la URL `http://localhost:3000/api/task`.

Haz clic en el botón `Send`
![image](https://github.com/02Alexis/taskapi/assets/99287560/22e3e159-7cc7-46ba-8dd5-67ed7f427793)

# Editar Tareas

Para editar o actualizar una tarea, sigue estos pasos:

1. Abre Thunder Client y haz clic en el botón `New Request`.
2. Selecciona el método **PUT** y utiliza la URL `http://localhost:3000/api/task/_id`. Reemplaza '_id' con la id correcta de la tarea.
3. En la sección `Body`, envía los siguientes datos como los desees actualizar, ya sea el título o la descripción de forma de una cadena JSON para actualizar la publicación:

```json
{
  "title": "new task editada"
}
```

Haz clic en el botón `Send`

![image](https://github.com/02Alexis/taskapi/assets/99287560/f4db87a2-f116-4239-91a5-acf8113c65e7)

# Eliminar Tareas

Para eliminar una tarea, sigue estos pasos:

1. Abre Thunder Client y haz clic en el botón `New Request`.
2. Selecciona el método **DELETE** y utiliza la URL `http://localhost:3000/api/task/_id`. Reemplaza '_id' con la id correcta de la tarea.

Haz clic en el botón `Send`

Recibirás una respuesta indicando que la tarea se eliminó correctamente `Status: 204 No Content`

![image](https://github.com/02Alexis/taskapi/assets/99287560/7481264f-dc38-4266-aaec-3b38e0b86fea)
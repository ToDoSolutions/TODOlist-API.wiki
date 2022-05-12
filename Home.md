# Bienvenidos a la wiki de TODOlist-API #

TODOlist es una API cuya función es organizar las tareas diarias de un usuario normal y corriente como podrías ser tú. Posee varias operaciones útiles resumidas en las siguientes tablas:

1. Task Resource

<table style="width: 100%; text-align: center;">
  <tr>
    <td style="width: 33%;"><i><b>HTTP</b></i></td>
    <td style="width: 33%;"><i><b>URI</b></i></td>
    <td style="width: 33%;"><i><b>Description</b></i></td>
  </tr>
  <tr>
    <td style="width: 100%; padding-top: 50px;">GET</td>
    <td style="width: 100%; padding-top: 50px;">/tasks</td>
    <td style="width: 100%; padding-top: 50px;">Retorna todas las tareas que hay en la API.
<ul>
<li><b>Order:</b> Ordena todas las tareas siguiendo el orden: título, estado, fecha de comienzo, fecha de finalización, prioridad, dificultad y duración.
</li>
<li><b>Limit:</b> Limita el número de las tareas que aparecerán tras una petición.
</li>
<li><b>Offset:</b> Muestra todas las tareas a partir de un número determinado.
</li>
<li><b>Fields:</b> Enseña de todas las tareas solamente los campos que se le especifique entre los siguientes: título, descripción, anotación, estado, fecha de comienzo, fecha de finalización, prioridad, dificultad y duración.
</li>
<li><b>Title:</b> Muestra todas las tareas que coincidan con el título que se ponga.
</li>
<li><b>Status:</b> Retorna todas las tareas que tengan el estado que se haya asignado entre los siguientes: draft, in revision, in progress, cancelled, done.
</li>
<li><b>StartDate:</b> Enseña todas las tareas que compartan la fecha de comienzo que se ponga.
</li>
<li><b>FinishedDate:</b> Enseña todas las tareas que compartan la fecha de finalización que se ponga.
</li>
<li><b>Priority:</b> Enseña todas las tareas que compartan la prioridad que se ponga.
</li>
<li><b>Description:</b> Enseña todas las tareas que compartan la descripción que se ponga.
</li>
<li><b>Duration:</b> Enseña todas las tareas que compartan la duración que se ponga.
</li>
</ul>
</td>
  </tr>
  <tr>
    <td style="width: 100%; padding-top: 50px;">GET</td>
    <td style="width: 100%; padding-top: 50px;">/tasks/{taskId}</td>
    <td style="width: 100%; padding-top: 50px;">
Devuelve la tarea cuya id coincida con la solicitada.
<ul>
<li><b>Fields:</b> Enseña de la tarea solamente los campos que se le especifique entre los siguientes: título, descripción, anotación, estado, fecha de comienzo, fecha de finalización, prioridad, dificultad y duración.</li>
</ul>
</td>
  </tr>
  <tr>
    <td style="width: 100%; padding-top: 50px;">POST</td>
    <td style="width: 100%; padding-top: 50px;">/tasks</td>
    <td style="width: 100%; padding-top: 50px;">Añade una nueva tarea que se guardará en formato JSON junto con las tareas ya almacenadas. (No es necesario pasar la id)</td>
  </tr>
  <tr>
    <td style="width: 100%; padding-top: 50px;">PUT</td>
    <td style="width: 100%; padding-top: 50px;">/tasks</td>
    <td style="width: 100%; padding-top: 50px;">Actualiza los atributos de una tarea específica. (Se debe incluir la id de la tarea en JSON)</td>
  </tr>
  <tr>
    <td style="width: 100%; padding-top: 50px;">DELETE</td>
    <td style="width: 100%; padding-top: 50px;">/tasks/{taskId}</td>
    <td style="width: 100%; padding-top: 50px;">Elimina la tarea cuya id coincida con la solicitada.</td>
  </tr>
</table>

1. User Resource

<table style="width: 100%; text-align: center;">
  <tr>
    <td style="width: 33%;"><i><b>HTTP</b></i></td>
    <td style="width: 33%;"><i><b>URI</b></i></td>
    <td style="width: 33%;"><i><b>Description</b></i></td>
  </tr>
  <tr>
    <td style="width: 100%; padding-top: 50px;">GET</td>
    <td style="width: 100%; padding-top: 50px;">/users</td>
    <td style="width: 100%; padding-top: 50px;">Vista de todos los usuarios que hay en la API.
<ul>
<li><b>Order:</b> Ordena todos los usuarios siguiendo el orden: título, estado, fecha de comienzo, fecha de finalización, prioridad, dificultad y duración.
</li>
<li><b>Limit:</b> Limita el número de los usuarios que aparecerán tras una petición.
</li>
<li><b>Offset:</b> Muestra todas los usuarios a partir de un número determinado.
</li>
<li><b>FieldsUser:</b> Enseña de todos los usuarios solamente los campos que se le especifique entre los siguientes: nombre, apellido, email, avatar, biografía, ubicación, tareas completadas.
</li>
<li><b>FieldsTask:</b> Enseña de todos los usuarios solamente los campos de las tareas que se le especifique entre los siguientes: título, descripción, anotación, estado, fecha de comienzo, fecha de finalización, prioridad, dificultad y duración.
</li>
<li><b>Name:</b> Muestra todos los usuarios que coincidan con el nombre que se ponga.
</li>
<li><b>Surname:</b> Muestra todos los usuarios que coincidan con el apellido que se ponga.
</li>
<li><b>Email:</b> Enseña todos los usuarios que coincidan con el email que se ponga.
</li>
<li><b>Location:</b> Enseña todos los usuarios que compartan la ubicación que se ponga.
</li>
<li><b>TaskCompleted:</b> Enseña todos los usuarios que compartan la el número de tareas completas que se ponga.
</li>
</ul>
</td>
  </tr>
  <tr>
    <td style="width: 100%; padding-top: 50px;">GET</td>
    <td style="width: 100%; padding-top: 50px;">/users/{userId}</td>
    <td style="width: 100%; padding-top: 50px;">Muestra el usuario cuya id coincida con la solicitada.
<ul>
<li><b>FieldsUser:</b> Enseña de un usuario solamente los campos que se le especifique entre los siguientes: nombre, apellido, email, avatar, biografía, ubicación, tareas completadas.
</li>
<li><b>FieldsTask:</b> Enseña de un usuario solamente los campos de las tareas que se le especifique entre los siguientes: título, descripción, anotación, estado, fecha de comienzo, fecha de finalización, prioridad, dificultad y duración.
</li>
</ul>
</td>
  </tr>
  <tr>
    <td style="width: 100%; padding-top: 50px;">POST</td>
    <td style="width: 100%; padding-top: 50px;">/users </td>
    <td style="width: 100%; padding-top: 50px;">Almacena un nuevo usuario que se guardará en formato JSON junto con los usuarios ya añadidos. (No es necesario poner la id)</td>
  </tr>
  <tr>
    <td style="width: 100%; padding-top: 50px;">POST</td>
    <td style="width: 100%; padding-top: 50px;">/users/{userId}/{taskId}</td>
    <td style="width: 100%; padding-top: 50px;">Asigna a un usuario del sistema una tarea específica que no tenía pendiente.</td>
  </tr>
  <tr>
    <td style="width: 100%; padding-top: 50px;">PUT</td>
    <td style="width: 100%; padding-top: 50px;">/users</td>
    <td style="width: 100%; padding-top: 50px;">Actualiza los atributos de un usuario específico. (Se debe incluir la id del usuario en JSON)</td>
  </tr>
  <tr>
    <td style="width: 100%; padding-top: 50px;">DELETE</td>
    <td style="width: 100%; padding-top: 50px;">/users/{userId}</td>
    <td style="width: 100%; padding-top: 50px;">Elimina el usuario cuya id coincida con la solicitada.</td>
  </tr>
  <tr>
    <td style="width: 100%; padding-top: 50px;">DELETE</td>
    <td style="width: 100%; padding-top: 50px;">/users/{userId}/{taskId}</td>
    <td style="width: 100%; padding-top: 50px;">Borra una tarea indicada por su id para un usuario determinado.</td>
  </tr>
</table>

1. GitHub Resource

<table>
  <tr>
    <td style="width: 100%; padding-top: 50px;">GET</td>
    <td style="width: 100%; padding-top: 50px;">/github/{account}/{repo}</td>
    <td style="width: 100%; padding-top: 50px;">Obtiene una tarea de un usuario de GitHub.
<ul>
<li><b>Status:</b> Obtiene las tareas que tengan el estado indicado.
</li>
<li><b>FinishedDate:</b> Obtiene las tareas que tengan la fecha de finalización indicada.
</li>
<li><b>Priority:</b> Obtiene las tareas que tengan la prioridad indicada.
</li>
<li><b>Difficulty:</b> Obtiene las tareas que tengan la dificultad indicada.
</li>
</ul>
</td>
  </tr>
<tr>
    <td style="width: 100%; padding-top: 50px;">GET</td>
    <td style="width: 100%; padding-top: 50px;">/github/{account}</td>
    <td style="width: 100%; padding-top: 50px;">Retorna un usuario de GitHub.</td>
  </tr>
<tr>
    <td style="width: 100%; padding-top: 50px;">POST</td>
    <td style="width: 100%; padding-top: 50px;">/github/{account}/{repo}</td>
    <td style="width: 100%; padding-top: 50px;">Añade una tarea a un usuario de GitHub.
<ul>
<li><b>Status:</b> Añade una tarea asignándole el estado indicado.
</li>
<li><b>FinishedDate:</b> Añade una tarea asignándole la fecha de finalización indicada.
</li>
<li><b>Priority:</b> Añade una tarea asignándole la prioridad indicada.
</li>
<li><b>Difficulty:</b> Añade una tarea asignándole la dificultad indicada.
</li>
</ul>
</td>
  </tr>
<tr>
    <td style="width: 100%; padding-top: 50px;">POST</td>
    <td style="width: 100%; padding-top: 50px;">/github/{account}</td>
    <td style="width: 100%; padding-top: 50px;">Añade un usuario de GitHub.</td>
  </tr>
</table>
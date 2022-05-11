# Welcome to the TODOlist-API wiki #

Creo que lo mejor sería explicar en esta página un poco que es el proyecto y luego en otras los recursos.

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
    <td style="width: 100%; padding-top: 50px;">Retorna todas las tareas que hay en la API.</td>
  </tr>
  <tr>
    <td style="width: 100%; padding-top: 50px;">GET</td>
    <td style="width: 100%; padding-top: 50px;">/tasks/{taskId}</td>
    <td style="width: 100%; padding-top: 50px;">Devuelve la tarea cuya id coincida con la solicitada.</td>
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
    <td style="width: 100%; padding-top: 50px;">Vista de todos los usuarios que hay en la API.</td>
  </tr>
  <tr>
    <td style="width: 100%; padding-top: 50px;">GET</td>
    <td style="width: 100%; padding-top: 50px;">/users/{userId}</td>
    <td style="width: 100%; padding-top: 50px;">Muestra el usuario cuya id coincida con la solicitada.</td>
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
    <td style="width: 100%; padding-top: 50px;">Más contenido</td>
    <td style="width: 100%; padding-top: 50px;">Más contenido</td>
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

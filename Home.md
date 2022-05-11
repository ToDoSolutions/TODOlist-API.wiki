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
    <td style="width: 100%; padding-top: 50px;">Más contenido</td>
    <td style="width: 100%; padding-top: 50px;">Más contenido</td>
  </tr>
  <tr>
    <td style="width: 100%; padding-top: 50px;">GET</td>
    <td style="width: 100%; padding-top: 50px;">Más contenido</td>
    <td style="width: 100%; padding-top: 50px;">Más contenido</td>
  </tr>
  <tr>
    <td style="width: 100%; padding-top: 50px;">GET</td>
    <td style="width: 100%; padding-top: 50px;">Más contenido</td>
    <td style="width: 100%; padding-top: 50px;">Más contenido</td>
  </tr>
  <tr>
    <td style="width: 100%; padding-top: 50px;">POST</td>
    <td style="width: 100%; padding-top: 50px;">Más contenido</td>
    <td style="width: 100%; padding-top: 50px;">Más contenido</td>
  </tr>
  <tr>
    <td style="width: 100%; padding-top: 50px;">PUT</td>
    <td style="width: 100%; padding-top: 50px;">Más contenido</td>
    <td style="width: 100%; padding-top: 50px;">Más contenido</td>
  </tr>
  <tr>
    <td style="width: 100%; padding-top: 50px;">PUT</td>
    <td style="width: 100%; padding-top: 50px;">Más contenido</td>
    <td style="width: 100%; padding-top: 50px;">Más contenido</td>
  </tr>
  <tr>
    <td style="width: 100%; padding-top: 50px;">DELETE</td>
    <td style="width: 100%; padding-top: 50px;">Más contenido</td>
    <td style="width: 100%; padding-top: 50px;">Más contenido</td>
  </tr>
</table>

# Documentación de TODOlist-API #

TODOlist es una API cuya función es organizar las tareas diarias de un usuario normal y corriente como podrías ser tú. Posee varias operaciones útiles resumidas en las siguientes tablas:

1. Task Resource.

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
<li><b>order:</b> Ordena todas las tareas siguiendo el orden: título, estado, fecha de comienzo, fecha de finalización, prioridad, dificultad y duración.
</li>
<li><b>limit:</b> Limita el número de las tareas que aparecerán tras una petición.
</li>
<li><b>offset:</b> Muestra todas las tareas a partir de un número determinado.
</li>
<li><b>fields:</b> Enseña de todas las tareas solamente los campos que se le especifique entre los siguientes: título, descripción, anotación, estado, fecha de comienzo, fecha de finalización, prioridad, dificultad y duración.
</li>
<li><b>title:</b> Muestra todas las tareas que coincidan con el título que se ponga.
</li>
<li><b>status:</b> Retorna todas las tareas que tengan el estado que se haya asignado entre los siguientes: draft, in revision, in progress, cancelled, done.
</li>
<li><b>startDate:</b> Enseña todas las tareas que a partir del siguiente criterio.
<ol>
<li><b>></b>:Devuelve aquellas que posteriores a la fecha indicada.</li>
<li><b><</b>:Devuelve aquellas que sean anteriores a la fecha indicada.</li>
<li><b>=</b>:Devuelve aquellas que sean iguales a la fecha indicada.</li>
</ol>
Se pueden combinar hasta dos operaciones de las anteriores dadas. 
</li>
<li><b>finishedDate:</b> Enseña todas las tareas a partir del siguiente criterio.
<ol>
<li><b>></b>:Devuelve aquellas que posteriores a la fecha indicada.</li>
<li><b><</b>:Devuelve aquellas que sean anteriores a la fecha indicada.</li>
<li><b>=</b>:Devuelve aquellas que sean iguales a la fecha indicada.</li>
</ol>
Se pueden combinar hasta dos operaciones de las anteriores dadas. 
</li>
<li><b>priority:</b> Enseña todas las tareas que compartan la prioridad que se ponga.
</li>
<li><b>difficulty:</b> Enseña todas las tareas que compartan la dificultad que se ponga.
</li>
<li><b>duration:</b> Enseña todas las tareas a partir del siguiente criterio.
<ol>
<li><b>></b>:Devuelve aquellos que superen el número indicado.</li>
<li><b><</b>:Devuelve aquellos que sean inferiores al número indicado.</li>
<li><b>=</b>:Devuelve aquellos que sean iguales al número indicado.</li>
</ol>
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
<li><b>fields:</b> Enseña de la tarea solamente los campos que se le especifique entre los siguientes: título, descripción, anotación, estado, fecha de comienzo, fecha de finalización, prioridad, dificultad y duración.</li>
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


2. User Resource.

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
<li><b>order:</b> Ordena todos los usuarios siguiendo el orden: título, estado, fecha de comienzo, fecha de finalización, prioridad, dificultad y duración.
</li>
<li><b>limit:</b> Limita el número de los usuarios que aparecerán tras una petición.
</li>
<li><b>offset:</b> Muestra todas los usuarios a partir de un número determinado.
</li>
<li><b>fieldsUser:</b> Enseña de todos los usuarios solamente los campos que se le especifique entre los siguientes: nombre, apellido, email, avatar, biografía, ubicación, tareas completadas.
</li>
<li><b>fieldsTask:</b> Enseña de todos los usuarios solamente los campos de las tareas que se le especifique entre los siguientes: título, descripción, anotación, estado, fecha de comienzo, fecha de finalización, prioridad, dificultad y duración.
</li>
<li><b>name:</b> Muestra todos los usuarios que coincidan con el nombre que se ponga.
</li>
<li><b>surname:</b> Muestra todos los usuarios que coincidan con el apellido que se ponga.
</li>
<li><b>email:</b> Enseña todos los usuarios que coincidan con el email que se ponga.
</li>
<li><b>location:</b> Enseña todos los usuarios que compartan la ubicación que se ponga.
</li>
<li><b>taskCompleted:</b> Realiza las siguientes funciones:
<ol>
<li><b>></b>:Devuelve aquellos que superen el número indicado.</li>
<li><b><</b>:Devuelve aquellos que sean inferiores al número indicado.</li>
<li><b>=</b>:Devuelve aquellos que sean iguales al número indicado.</li>
</ol>
Se pueden combinar hasta dos operaciones de las anteriores dadas. 
</li>
</ul>
</td>
  </tr>
  <tr>
    <td style="width: 100%; padding-top: 50px;">GET</td>
    <td style="width: 100%; padding-top: 50px;">/users/{userId}</td>
    <td style="width: 100%; padding-top: 50px;">Muestra el usuario cuya id coincida con la solicitada.
<ul>
<li><b>fieldsUser:</b> Enseña de un usuario solamente los campos que se le especifique entre los siguientes: nombre, apellido, email, avatar, biografía, ubicación, tareas completadas.
</li>
<li><b>fieldsTask:</b> Enseña de un usuario solamente los campos de las tareas que se le especifique entre los siguientes: título, descripción, anotación, estado, fecha de comienzo, fecha de finalización, prioridad, dificultad y duración.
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


3. Group Resource.

<table style="width: 100%; text-align: center;">
  <tr>
    <td style="width: 33%;"><i><b>HTTP</b></i></td>
    <td style="width: 33%;"><i><b>URI</b></i></td>
    <td style="width: 33%;"><i><b>Description</b></i></td>
  </tr>
  <tr>
    <td style="width: 100%; padding-top: 50px;">GET</td>
    <td style="width: 100%; padding-top: 50px;">/groups</td>
    <td style="width: 100%; padding-top: 50px;">Vista de todos los grupos que hay en la API.
<ul>
<li><b>order:</b> Ordena todos los grupos siguiendo el orden: nombre, descripción, fecha de creación, usuarios, número de tareas.
</li>
<li><b>limit:</b> Limita el número de los grupos que aparecerán tras una petición.
</li>
<li><b>offset:</b> Muestra todas los grupos a partir de un número determinado.
</li>
<li><b>fieldsGroup:</b> Enseña de todos los grupos solamente los campos que se le especifique entre los siguientes: nombre, descripción, fecha de creación, usuarios, número de tareas.
</li>
<li><b>fieldsUser:</b> Enseña de todos los usuarios solamente los campos que se le especifique entre los siguientes: nombre, apellido, email, avatar, biografía, ubicación, tareas completadas.
</li>
<li><b>fieldsTask:</b> Enseña de todos los usuarios solamente los campos de las tareas que se le especifique entre los siguientes: título, descripción, anotación, estado, fecha de comienzo, fecha de finalización, prioridad, dificultad y duración.
</li>
<li><b>name:</b> Muestra todos los grupos que coincidan con el nombre que se ponga.
</li>
<li><b>description:</b> Muestra todos los usuarios que coincidan con la descripción que se ponga.
</li>
<li><b>numTasks:</b> Muestra todos los grupos a partir de los siguientes criterios.
<ol>
<li><b>></b>:Devuelve aquellos que superen el número indicado.</li>
<li><b><</b>:Devuelve aquellos que sean inferiores al número indicado.</li>
<li><b>=</b>:Devuelve aquellos que sean iguales al número indicado.</li>
</ol>
Se pueden combinar hasta dos operaciones de las anteriores dadas. 
<li><b>createdDate:</b> Enseña todos los grupos a partir de los siguientes criterios.
<ol>
<li><b>></b>:Devuelve aquellas que posteriores a la fecha indicada.</li>
<li><b><</b>:Devuelve aquellas que sean anteriores a la fecha indicada.</li>
<li><b>=</b>:Devuelve aquellas que sean iguales a la fecha indicada.</li>
</ol>
</li>
</td>
  </tr>
  <tr>
    <td style="width: 100%; padding-top: 50px;">GET</td>
    <td style="width: 100%; padding-top: 50px;">/groups/{groupId}</td>
    <td style="width: 100%; padding-top: 50px;">Muestra el grupo cuya id coincida con la solicitada.
<li><b>fieldsGroup:</b> Enseña de todos los grupos solamente los campos que se le especifique entre los siguientes: nombre, descripción, fecha de creación, usuarios, número de tareas.
</li>
<li><b>fieldsUser:</b> Enseña de todos los usuarios solamente los campos que se le especifique entre los siguientes: nombre, apellido, email, avatar, biografía, ubicación, tareas completadas.
</li>
<li><b>fieldsTask:</b> Enseña de todos los usuarios solamente los campos de las tareas que se le especifique entre los siguientes: título, descripción, anotación, estado, fecha de comienzo, fecha de finalización, prioridad, dificultad y duración.
</li>
</td>
  </tr>
  <tr>
    <td style="width: 100%; padding-top: 50px;">POST</td>
    <td style="width: 100%; padding-top: 50px;">/groups</td>
    <td style="width: 100%; padding-top: 50px;">Almacena un nuevo grupo que se guardará en formato JSON junto con los usuarios ya añadidos. (No es necesario poner la id)</td>
  </tr>
  <tr>
    <td style="width: 100%; padding-top: 50px;">POST</td>
    <td style="width: 100%; padding-top: 50px;">/groups/{groupId}/user/{userId}</td>
    <td style="width: 100%; padding-top: 50px;">Añade a un grupo del sistema un nuevo usuario específico.</td>
  </tr>
  <tr>
    <td style="width: 100%; padding-top: 50px;">POST</td>
    <td style="width: 100%; padding-top: 50px;">/groups/{groupId}/task/{taskId}</td>
    <td style="width: 100%; padding-top: 50px;">Añade a un grupo del sistema una nueva tarea específica.</td>
  </tr>
  <tr>
    <td style="width: 100%; padding-top: 50px;">PUT</td>
    <td style="width: 100%; padding-top: 50px;">/groups</td>
    <td style="width: 100%; padding-top: 50px;">Actualiza los atributos de un grupo específico. (Se debe incluir la id del usuario en JSON)</td>
  </tr>
  <tr>
    <td style="width: 100%; padding-top: 50px;">DELETE</td>
    <td style="width: 100%; padding-top: 50px;">/groups/{groupId}</td>
    <td style="width: 100%; padding-top: 50px;">Elimina el grupo cuya id coincida con la solicitada.</td>
  </tr>
  <tr>
    <td style="width: 100%; padding-top: 50px;">DELETE</td>
    <td style="width: 100%; padding-top: 50px;">/groups/{groupId}/user/{userId}</td>
    <td style="width: 100%; padding-top: 50px;">Borra un usuario indicado por su id para un grupo determinado.</td>
  </tr>
  <tr>
    <td style="width: 100%; padding-top: 50px;">DELETE</td>
    <td style="width: 100%; padding-top: 50px;">/groups/{groupId}/task/{taskId}</td>
    <td style="width: 100%; padding-top: 50px;">Borra la tarea de todos los usuarios de la organización que tengan esa tarea.</td>
  </tr>
</table>


4. GitHub Resource.

<table>
<tr>
    <td style="width: 100%; padding-top: 50px;">GET</td>
    <td style="width: 100%; padding-top: 50px;">/github/repos/{account}</td>
    <td style="width: 100%; padding-top: 50px;">Obtiene todas las tareas de un usuario de GitHub</td>
  </tr>
  <tr>
    <td style="width: 100%; padding-top: 50px;">GET</td>
    <td style="width: 100%; padding-top: 50px;">/github/{account}/{repo}</td>
    <td style="width: 100%; padding-top: 50px;">Obtiene una tarea de un usuario de GitHub.
<ul>
<li><b>status:</b> Añade una tarea asignándole el estado indicado.
</li>
<li><b>finishedDate:</b> Añade una tarea asignándole la fecha de finalización indicada.
</li>
<li><b>priority:</b> Añade una tarea asignándole la prioridad indicada.
</li>
<li><b>difficulty:</b> Añade una tarea asignándole la dificultad indicada.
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
<li><b>status:</b> Añade una tarea asignándole el estado indicado.
</li>
<li><b>finishedDate:</b> Añade una tarea asignándole la fecha de finalización indicada.
</li>
<li><b>priority:</b> Añade una tarea asignándole la prioridad indicada.
</li>
<li><b>difficulty:</b> Añade una tarea asignándole la dificultad indicada.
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

Datos sobre la integración de la API de Pokémon con esta API.

<table style="width: 100%; text-align: center;">
  <tr>
    <td style="width: 100%; padding-top: 50px;">GET</td>
    <td style="width: 100%; padding-top: 50px;">/pokemon</td>
    <td style="width: 100%; padding-top: 50px;">Obtiene a todos los pokémon.</td>
  </tr>
<tr>
    <td style="width: 33%;"><i><b>HTTP</b></i></td>
    <td style="width: 33%;"><i><b>URI</b></i></td>
    <td style="width: 33%;"><i><b>Description</b></i></td>
  </tr>
  <tr>
    <td style="width: 100%; padding-top: 50px;">GET</td>
    <td style="width: 100%; padding-top: 50px;">/pokemon/{name}</td>
    <td style="width: 100%; padding-top: 50px;">Obtiene una tarea relacionada con un pokémon específico que hay en la API.
<ul>
<li><b>status:</b> Devuelve las tareas con el pokémon según tengan el estado que se le pase.
</li>
<li><b>finishedDate:</b> Devuelve las tareas con el pokémon según coincidan con la fecha de finalización que se le pase.
</li>
<li><b>priority:</b> Devuelve las tareas con el pokémon según coincidan con la prioridad que se le pase.
</li>
</ul>
</td>
  </tr>
  <tr>
    <td style="width: 100%; padding-top: 50px;">POST</td>
    <td style="width: 100%; padding-top: 50px;">/pokemon/{name}</td>
    <td style="width: 100%; padding-top: 50px;">Crea una tarea relacionada con un pokémon determinado dado su nombre.
<ul>
<li><b>status:</b> Devuelve las tareas con el pokémon según tengan el estado que se le pase.
</li>
<li><b>finishedDate:</b> Devuelve las tareas con el pokémon según coincidan con la fecha de finañización que se le pase.
</li>
<li><b>priority:</b> Devuelve las tareas con el pokémon según coincidan con la prioridad que se le pase.
</li>
</ul>
</td>
  </tr>
 </table> 
## 1 - Equipo de desarrollo
___

> |Proyecto:| ICONIC||
> |---|---|---|
> |**Grupo:**|#19||
> |**Integrantes:**|**Nombre:**|**Rol**|
> |1|Darwin Moreno G.| _Scrum Master / Desarrollador_|
> |2|Veiko Quiroz|_Desarrollador_|
> |3|Mauricio Corredor|_Desarrollador / Representante ante el PO_|
> |4|Ricardo Arango|_Desarrollador_|

## 2 - Contexto
___
El propósito de esta herramienta web denominada *ICONIC* es ofrecer a los melómanos, coleccionistas y personas con grandes volúmenes de música recolectada, la posibilidad de almacenar en línea la información de su colección musical, y tener un espacio para buscar y ubicar las canciones y álbumes que quiere escuchar de su colección de manera más fácil.
La versión inicial de la aplicación, un _release_ no comercial, posee las siguientes funcionalidades.



> * Iniciar sesión 
> * Listar álbumes 
> * Crear álbum 
> * Modificar álbum 
> * Borrar álbum 
> * Ver detalle de álbum 
> * Listar canciones 
> * Crear canción 
> * Modificar canción 
> * Borrar canción 
> * Ver canción 
> * Buscar canción por título 
> * Buscar canción por intérprete 
> * Buscar álbum por título 
> * Asociar canción con álbum 

Esta version "0" pretende ser evolucionado hacia una aplicación comercial para que los diferentes usuarios melomanos puedan acceder a ella y disfrutar de las características novedosas que confluye en una fuente de recursos discográficos y red social para compartir gustos y comentarios ampliando los conocimientos musicales de quienes participan de ella.

## 3 - Requerimientos
___
De acuerdo a lo anterior, el objetivo del proyecto es evolucionar Ionic para convertirlo en un Producto Mínimo Viable (MVP, por sus siglas en inglés) completamente usable y funcional. Esto implica realizar mejoras a su interfaz web y a la navegación entre pantallas, e incluir nuevas funcionalidades para cautivar a posibles inversionistas.
Los requerimientos de las siguientes funcionalidades se resumen enseguida:

> |Funcionalidad|Descripción|
> |---|---|
> |*Canciones favoritas*|Los usuarios podrán seleccionar una canción como favorita y deseleccionarla cuando deseen. Este criterio será tenido en cuenta al buscar canciones pues las canciones favoritas que cumplan con el criterio de búsqueda aparecen siempre en las primeras posiciones|
> |*Filtrado*|Los usuarios podrán filtrar álbumes y canciones por nombre, intérprete o género|
> |*Compartir con amigos*|Se espera que los usuarios registrados en la aplicación puedan compartir sus álbumes y canciones|
> |*Generar hilos de conversación*|Los usuarios deben poder comentar la información de los álbumes y canciones generando hilos de conversación sobre temas relevantes o curiosidades|
> |*Puntuación*|Dependiendo de la calidad de los comentarios recibidos, los usuarios podrán calificarse entre sí. El promedio de las calificaciones recibidas se verá reflejado en el perfil del usuario.|
> |*Notificaciones*|Los usuarios podrán saber cuándo las canciones y álbumes compartidos por ellos han sido comentados y quién lo hizo|

De acuerdo a estos requerimientos funcionales se han planteado las siguientes **Historias de Usuario (HU)** como respuesta bajo un marco ágil de desarrollo SCRUM las cuales son gestionadas y controladas por medio del [Product Backlog](https://procesos-agiles-test.atlassian.net/jira/software/projects/G19/boards/6/backlog) en la aplicación Jira.

> |#|Identificador HU|Nombre HU|Descripción|
> |---|---|---|---|
> |1|[GF01](https://github.com/MISW-4102-ProcesosDeDesarrolloAgil/MISW4201-202114-Grupo19/wiki/GF01)|Dar el atributo de favorito a una canción|**COMO** usuario de la plataforma **QUIERO** poder dar la calidad de favorito a una canción **PARA** que sirva de criterio de filtrado y búsqueda dentro de la plataforma |
> |2|[GF02](https://github.com/MISW-4102-ProcesosDeDesarrolloAgil/MISW4201-202114-Grupo19/wiki/GF02)|Quitar el atributo de favorito a una canción|**COMO** usuario de la plataforma **QUIERO** poder quitar la calidad de favorito a una canción **PARA** que sirva de criterio de filtrado y búsqueda dentro de la plataforma |
> |3|[GF03](https://github.com/MISW-4102-ProcesosDeDesarrolloAgil/MISW4201-202114-Grupo19/wiki/GF03)|Ordenar canciones favoritas|**COMO** usuario de la aplicación **DESEO** poder ver de manera ordenadas las canciones favoritas siendo estas ubicadas en las primeras posiciones PARA que sea mas visible, fácil uso y búsqueda. |
> |4|[FE01](https://github.com/MISW-4102-ProcesosDeDesarrolloAgil/MISW4201-202114-Grupo19/wiki/FE01)|Filtrar Canción por genero| **COMO** usuario de la plataforma **QUIERO** poder filtrar el listado de Canciones por el el atributo genero, **PARA** poder seleccionar de la lista completa aquellas que pertenezcan a ese "genero" y así rápidamente poder encontrar canciones similares facilitando la búsqueda general|
> |5|[FE02](https://github.com/MISW-4102-ProcesosDeDesarrolloAgil/MISW4201-202114-Grupo19/wiki/FE02)|Filtrar Canción por nombre| **COMO** usuario de la plataforma **QUIERO** poder filtrar el listado de los Álbumes y las canciones por el nombre que desee, **PARA** encontrar rápidamente la canción o Álbum al cual deseo ver el detalle y poder tomar acciones como compartir, reproducir, o seleccionar como favorita|
> |6|[FE03](https://github.com/MISW-4102-ProcesosDeDesarrolloAgil/MISW4201-202114-Grupo19/wiki/FE03)|Filtrar Canción por intérprete| **COMO** usuario de la plataforma **QUIERO** poder filtrar una canción por interprete, **PARA** que sirva de criterio de filtrado y búsqueda dentro de la plataforma y tener el listado de los canciones de un interprete específico |
> |7|[FE04](https://github.com/MISW-4102-ProcesosDeDesarrolloAgil/MISW4201-202114-Grupo19/wiki/FE04)|Filtrar Álbum por género| **COMO** usuario de la plataforma **QUIERO** poder filtrar el listado de Álbumes por el el atributo genero, **PARA** poder seleccionar de la lista completa aquellos que pertenezcan a ese "genero" y así rápidamente poder encontrar álbumes similares facilitando la búsqueda general |
> |8|[FE05](https://github.com/MISW-4102-ProcesosDeDesarrolloAgil/MISW4201-202114-Grupo19/wiki/FE05)|Filtrar Álbum por nombre|**COMO** usuario de la plataforma **QUIERO** poder filtrar un Álbum por nombre, **PARA** que sirva de criterio de filtrado y búsqueda dentro de la plataforma y poder obtener rápidamente acceso a un álbum conociendo su nombre |
> |9|[FE06](https://github.com/MISW-4102-ProcesosDeDesarrolloAgil/MISW4201-202114-Grupo19/wiki/FE06)|Filtrar Álbum por interprete| **COMO** usuario de la plataforma **QUIERO** poder filtrar un Álbum por interprete, **PARA** que sirva de criterio de filtrado y búsqueda dentro de la plataforma y tener el listado de los Álbumes de un interprete específico|
> |10|[CA01](https://github.com/MISW-4102-ProcesosDeDesarrolloAgil/MISW4201-202114-Grupo19/wiki/CA01)|Listar usuarios registrados|**COMO** usuario de la plataforma **QUIERO** poder ver una lista de los usuarios registrados **PARA** que se pueda elegir los usuarios con quien se desea compartir un álbum o canción |
> |11|[CA02](https://github.com/MISW-4102-ProcesosDeDesarrolloAgil/MISW4201-202114-Grupo19/wiki/CA02)|Compartir canción con usuario|**COMO** usuario de la plataforma **QUIERO** poder compartir una canción con un usuario registrado, **PARA** que otros usuarios puedan acceder a nuevas canciones y puedan conocer los recursos disponibles |
> |12|[CA03](https://github.com/MISW-4102-ProcesosDeDesarrolloAgil/MISW4201-202114-Grupo19/wiki/CA03)|Compartir Álbum con usuario|**COMO** usuario de la plataforma **QUIERO** poder compartir un álbum con un usuario registrado, **PARA** que otros usuarios puedan acceder a nuevos álbumes y puedan conocer los recursos disponibles|
> |13|[CH01](https://github.com/MISW-4102-ProcesosDeDesarrolloAgil/MISW4201-202114-Grupo19/wiki/CH01)|Comentar Álbum compartido| **COMO** usuario de la plataforma **QUIERO** poder comentar en un hilo de un Álbum **PARA** que los usuarios a quienes se les compartió el Álbum, puedan hacer los comentarios con respecto a cualquier detalle del álbum |@Mauricio Corredor|@Veiko Quiroz|7|
> |14|[CH02]()|Comentar Canción compartida||
> |15|[CH03]()|Crear comentario de un comentario (un nivel)| |
> |16|[GP01]()|Dar puntuación a usuario| |
> |17|[GP02](https://github.com/MISW-4102-ProcesosDeDesarrolloAgil/MISW4201-202114-Grupo19/wiki/GP02)|Calcular promedio puntuación de usuario| |
> |18|[GP03]()|Publicar puntuación| |
> |19|[GN01]()|Crear notificación| |
> |20|[GN02]()|Enviar notificación a usuario| |
> |21|[GF05](https://github.com/MISW-4102-ProcesosDeDesarrolloAgil/MISW4201-202114-Grupo19/wiki/GF05)|Dar atributo favorito a Álbum|**COMO** usuario de la plataforma **QUIERO** poder dar la calidad de favorito a un álbum **PARA** que sirva de criterio de filtrado y búsqueda dentro de la plataforma |
> |22|[GF06](https://github.com/MISW-4102-ProcesosDeDesarrolloAgil/MISW4201-202114-Grupo19/wiki/GF06)|Quitar atributo favorito a Álbum|**COMO** usuario de la plataforma **QUIERO** poder quitar la calidad de favorito a un Álbum, **PARA** que sirva de criterio de filtrado y búsqueda dentro de la plataforma y de esta manera que no salgan cuando se listen, dado que no son de mi gusto  |
> |23|[GF08](https://github.com/MISW-4102-ProcesosDeDesarrolloAgil/MISW4201-202114-Grupo19/wiki/GF08)|Ordenar Álbumes|**COMO** usuario de la aplicación **DESEO** poder ver de manera ordenadas los álbumes siendo estos ubicadas en la pestaña álbum PARA que sea mas visible, fácil uso y búsqueda. |
> |24|[UI01]()|Logo| |
> |25|[UI02]()|Otros| |

## 4 - Control de cambios

|ID Cambio|C001| 
|---|---|
|*Tipo*|| 
|*Tecnología*|| 
|*Cambio*||
|*Impacto*||
|*Decisión*|| 




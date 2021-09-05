
  
## GitFlow  
### Repositorios  
---  
  
|Nombre   |Herramienta |Ubicación (url/directorio)   |Propósito   |  
|---|---|--|---|  
|MISW4201-202114-Grupo19  |Github |https://github.com/MISW-4102-ProcesosDeDesarrolloAgil/MISW4201-202114-Grupo19 |Control de versiones de la aplicación, repositorio documental |  
|Grupo19-Ionic App |Jira|https://procesos-agiles-test.atlassian.net/jira/software/projects/G19/boards/6/backlog |Seguimiento y control del product backlog y seguimientos a las HU de cada sprint |  
    
### Ramas  
---  
    
|Nombre rama   |Propósito   |  
|---|---|  
|Master / Main   | Esta rama contiene el paquete de funcionalidades entregadas al cliente.   |  
|Release   | Esta rama contiene el paquete de funcionalidades listas para ser entregadas al cliente, aquí se pueden realizar ajustes menores a la funcionalidad, pruebas o documentación de código.   |  
|Desarrollo   | En esta rama se integran los cambios desarrollados en cada feature. |  
|Features   | Cada rama feature contiene la implementación de una funcionalidad o historia de usuario. |  
  

### Acuerdos  
---
| Acción| Quién| Cuándo| Dónde |  
|---------------|------------------|---------------|------------------ |  
| Clonar el repositorio central| El equipo de desarrolladores|  Al iniciar el proyecto  | A la maquina local de cada desarrollador |  
| Desde la rama Develop se saca la rama Feature, el nombre de la rama debe ser <Feature>/<nombre HU> | El desarrollador responsable de la HUXXX | Durante el desarrollo | En la maquina local de cada desarrollador y en el remoto |  
| Se hace el desarrollo en feature de la rama local feature y se hace luego push a la feature remoto | El desarrollador responsable de la HUXXX | Al finalizar el desarrollo de la feature. Verificar que se corrieron y se pasaron todos los tests| En la maquina local de cada desarrollador. |  
| se hace un Pull Request para pedir aprobacion de Merge con la rama develop desde feature| El desarrollador responsable de la HUXXX | Pull Request| Repositorio remoto |  
| desde la rama develop se saca una rama release | El desarrollador responsable de la HUXXX | cuando se va a subir a Release| Repositorio remoto |  
| Desde la rama release se hace el pull request a master y despues de ser aprobado se hace el Pull Request a Develop | El desarrollador responsable de la HUXXX | cuando se va a subir a master y se va a pasar a develop sin ningun cambio| Repositorio remoto |  

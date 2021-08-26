{\rtf1\ansi\ansicpg1252\cocoartf2580
\cocoatextscaling0\cocoaplatform0{\fonttbl\f0\fmodern\fcharset0 Courier;}
{\colortbl;\red255\green255\blue255;\red0\green0\blue0;}
{\*\expandedcolortbl;;\cssrgb\c0\c0\c0;}
\margl1440\margr1440\vieww27180\viewh16380\viewkind0
\deftab720
\pard\pardeftab720\partightenfactor0

\f0\fs26 \cf0 \expnd0\expndtw0\kerning0
\
## GitFlow\
\
\
A continuaci\'c3\'b3n se propone un flujo de trabajo base para el desarrollo del proyecto del curso. Evaluar en equipo si est\'c3\'a1n de acuerdo con las ramas propuestas, realizar los ajustes que consideren necesarios y completar la informaci\'c3\'b3n solicitada.\
\
### Repositorios\
---\
\
|Nombre   |Ubicaci\'c3\'b3n (url/directorio)   |Prop\'c3\'b3sito   |\
|---|---|---|\
|\
MISW4201-202114-Grupo19   |https://github.com/MISW-4102-ProcesosDeDesarrolloAgil/MISW4201-202114-Grupo19 |<< Prop\'c3\'b3sito repositorio >>   |\
\
  \
### Ramas\
---\
  \
|Nombre rama   |Prop\'c3\'b3sito   |\
|---|---|\
|Master / Main   | Esta rama contiene el paquete de funcionalidades entregadas al cliente.   |\
|Release   | Esta rama contiene el paquete de funcionalidades listas para ser entregadas al cliente, aqu\'c3\'ad se pueden realizar ajustes menores a la funcionalidad, pruebas o documentaci\'c3\'b3n de c\'c3\'b3digo.   |\
|Desarrollo   | En esta rama se integran los cambios desarrollados en cada feature. |\
|Features   | Cada rama feature contiene la implementaci\'c3\'b3n de una funcionalidad o historia de usuario. |\
\
  \
### Acuerdos\
| Acci\'f3n| Qui\'e9n| Cu\'e1ndo| D\'f3nde |\
|---------------|------------------|---------------|------------------ |\
| Clonar el repositorio central| El equipo de desarrolladores|  Al iniciar el proyecto  | A la maquina local de cada desarrollador |\
| Desde la rama Develop se saca la rama Feature | El desarrollador responsable de la HUXXX | Durante el desarrollo | En la maquina local de cada desarrollador y en el remoto |\
| Se hace el desarrollo en feature de la rama local feature y se hace luego push a la feature remoto | El desarrollador responsable de la HUXXX | Al finalizar el desarrollo de la feature. Verificar que se corrieron y se pasaron todos los tests| En la maquina local de cada desarrollador. |\
| se hace un Pull Request para pedir aprobacion de Merge con la rama develop desde feature| El desarrollador responsable de la HUXXX | Pull Request| Repositorio remoto |\
| desde la rama develop se saca una rama release | El desarrollador responsable de la HUXXX | cuando se va a subir a Release| Repositorio remoto |\
| Desde la rama release se hace el pull request a master y despues de ser aprobado se hace el Pull Request a Develop | El desarrollador responsable de la HUXXX | cuando se va a subir a master y se va a pasar a develop sin ningun cambio| Repositorio remoto |\
}
## Objetivos

Al finalizar el participante estará en capacidad de desplegar y ejecutar la aplicación asignada a su grupo desde su Máquina Virtual. 

## Conceptos básicos

`Vista de Despliegue`
La siguiente figura ilustra el despliegue que se va realizar de la aplicación: 

![Despliegue](https://cacoo.com/diagrams/JLOctXmNMxeNk7vl-EF448.png)

1. Nodo Browser: La lógica de presentación se ejecuta sobre el browser del lado del cliente dado que los componentes son HTML5 y Javascript.
2. Nodo Servidor de Aplicaciones: Contienen la lógica de negocio y atiende las peticiones realizadas por el cliente.
3. Nodo Base de Datos: Mantiene la información persistente de la aplicación.

`Vista de Desarrollo`

Al Clonar el repositorio git en el ID de desarrollo (en nuestro caso Netbeans) tenemos tres proyectos así:

![Poyectos](http://kaosterra.gitbooks.io/wiki-appoteca/content/chapters/arq/img/dev_all.png)

El primer proyecto es un proyecto maven que contiene el archivo pom.xml general de la palicación. Este proyecto define que la aplicación está compuesta de dos módulos: el módulo web y el módulo logic. 

El proyecto web contiene el frontend y también los servicios restful. El proyecto logic contiene los EJBs y la persistencia de la aplicación. 

El proceso de construcción que está definido, empaqueta un único war que incluye ambos proyectos. 

## Ciclo vida de la construcción y despliegue de la aplicación

1. Sobre el proyecto maven ejecute la acción _Clean and Build_
2. Sobre el proyecto web ejecute la acción _Run_

SI es la primera vez que está haciendo este proceso seguramente va a tener un error sobre la configuración de _stormpath_ y _shiro_. Para resolver este problema debe realizar los siguientes pasos: 


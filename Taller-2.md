## Objetivo

El propósito de este taller es que el estudiante pueda familiarizarse con la arquitectura del proyecto implementado un nuevo servicio rest cuya lógica implementa un query _avanzado _en la base de datos y realiza una  visualización del resultado en el frontend.

## Requisitos
* Ambiente de desarrollo (NetBeans 8.0.2)
* Proyecto del equipo
* Realizar el taller 1.

Para este taller se va adicionar la funcionalidad de encontrar el producto más económico asociado con un libro. Para ésto vamos a agregar en el frontEnd el botón find cheapest en cada producto del catálogo. Una vez un cliente presione el botón, el servicio debe mostrar el producto más económico para el libro seleccionado. La figura muestra el alcance propuesto para este taller. 

[Mockup](https://drive.google.com/file/d/0B6OEE7egY7XkWDNRZHdLd0lGMWs/view?usp=sharing)

## Actividades


| Backend |Front-End| API Rest|
---|---|---
Agregar un NamedQuery dentro de la entidad de producto.| Agregar el botón Find Cheapest en el template de catálogo.|
Agregar el método que ejecuta el anterior NamedQuery en el archivo ProductPersistence.| Asociar el evento click del botón anterior a una función que realice el llamado al servicio.|
Agregar el llamado al método anterior dentro del archivo de lógica ProductLogic| |
Exponer en la interfaz IProductLogic el método anteriormente creado.|  |Crear un nuevo servicio Rest que devuelve el producto más económico para un libro dado.|










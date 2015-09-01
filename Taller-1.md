
## Objetivo
El propósito de este taller es que el estudiante pueda familiarizarse con la arquitectura del proyecto haciendo cambios en la capa web para adicionar un campo y realizando cambios en el backend para persistir éste.
## Requisitos
Ambiente de desarrollo (NetBeans 8.0.2)
Proyecto del equipo
Realizar el tutorial inicial - Creación de usuarios en Stormpath ...
## Actividades

Como primer paso usted debe realizar la ejecución del proyecto asignado a su equipo. Si tiene dudas usted puede dirigirse al [Taller Inicial](Taller Inicial). 

Una vez verificado el funcionamiento del proyecto, usted debe agregar un campo adicional a la entidad principal de su negocio (ej: mpArt -> ArtWork o mpcellPhone -> CellPhone ), para éste taller se realizará el cambio en el MarketPlace de un librería (mpBooks) el cual contiene la misma arquitectura que los proyectos de clase. 
Para mpbooks  se adicionará la fecha de publicación del libro, usted puede elegir cualquier otro atributo. Para hacer éste cambio se necesita realizar los siguientes ajustes:

`Front-End`

* Agregar campo al modelo de book
* Invocar el atributo de book en la plantilla html de product (Catálogo)

`Backend`

* Agregar campo en el DTO de Book con getters y setters
* Agregar campo en la Entidad de Book con getters y setters
* Agregar campo en el archivo Converter de Book


## Backend

Como se desea agregar un campo a Book,  es necesario agregar un nuevo atributo en la clase BookDTO. Esta clase se encuentra en el paquete dtos del proyecto mp-books.logic, la figura 1 muestra la ubicación del paquete dtos dentro del árbol de proyectos.

![Archivos DTOs](https://drive.google.com/file/d/0B6OEE7egY7XkaUZoeTVlRHN2LU0/view)
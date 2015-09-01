## Objetivos
El propósito de este taller es que el estudiante pueda familiarizarse con la arquitectura del proyecto agregando la funcionalidad de ver las reseñas de un producto del catálogo.


##Desarrollo
En el contexto del MarketPlace de libros se desea agregar reseñas para cada libro que pertenece al catálogo de productos. Para esto usted debe realizar los siguientes pasos:

###Backend

* Adicionar en la entidad de libro - BookEntity la relación uno a muchos (one to many) hacia las reseñas o reviews junto con sus métodos get y set.
* Crear la entidad ReviewEntity
* Crear el DTO para Review
* Crear el converter para Review

###Frontend
* Adicionar el botón “Reviews” en cada producto del catálogo y realizar el llamado a la función que visualiza los reviews en la pantalla.
* Adicionar el div que visualizará los Reviews dentro del template del catalogo.


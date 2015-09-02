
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

Como se desea agregar un campo a Book,  es necesario agregar un nuevo atributo en la clase BookDTO. Esta clase se encuentra en el paquete dtos del proyecto mp-books.logic.

La clase BookDTO al igual que todas las clases DTO, (donde DTO hace alusión a Data Transfer Object) al ser instanciadas generan un objeto que transporta datos que debe viajar a través de la capa de servicios RESTful. Al abrir el archivo BookDTO se adiciona el atributo publicationDate de tipo Date a la clase y se agregan los métodos para acceder y modificar el valor del atributo:  get y set respectivamente, el siguiente fragmento de código muestra la modificación de la clase BookDTO:

``` java
    public class BookDTO {

        private Long id;
        private String name;
        private String description;
        private String image;
        private String isbn;
        private Date publicationDate;    // Nuevo atributo
        ...
        public Date getPublicationDate() {
          return publicationDate;
        }

       public void setPublicationDate(Date publicationDate) {
         this.publicationDate = publicationDate;
       }
    }
```

Hasta ahora sólo hemos agregado un atributo a la clase que se encargará del transporte de los datos entre las capas; es necesario agregar el atributo a la clase _Entity _la cual en ejecución va a hacer un mapeo de los atributos a las tablas de la base de datos. Para nuestro caso el atributo es de tipo _Date_, por lo que se necesita especificar el tipo de formato a persistir, mediante la anotación de JPA _@Temporal_ (TemporalType.xxx), usted puede especificar el tipo de formato. Para este caso sólo vamos a registrar la fecha sin hora, por lo tanto se usa _@Temporal (TemporalType.DATE)_. El siguiente fragmento de código muestra un ejemplo de cómo adicionar el campo _publicationDate _en la entidad. Observe que la entidad también tiene get y set para acceder al valor del atributo.

``` java
    @Entity
    public class BookEntity implements Serializable {

        @Id
        @GeneratedValue(generator = "Book")
        private Long id;

        private String name;
        private String description;
        private String image;
        private String isbn;
    
        @Temporal(TemporalType.DATE)  // Nuevo a tributo y definición de formato
        private Date publicationDate;  

        public Date getPublicationDate() {
            return publicationDate;
        }

        public void setPublicationDate(Date publicationDate) {
            this.publicationDate = publicationDate;
        }
        ...
    }
```
Para finalizar la modificación en el backend es necesario modificar la clase _converter _para Book; esta clase realiza la conversión entre DTOs y Entidades y tiene diferentes métodos de conversión (full, basic, list y ref - _Ver documentación Arquitectura_). Para este caso sólo se va a modificar los métodos básic y ref para las conversiones DTO to Entity y Entity to DTO.

Para los métodos _basicEntity2DTO _y _basicDTO2Entity_: Se adiciona la línea que realiza el mapeo del nuevo atributo entre entidad al dto y viceversa.

``` java
    public abstract class BookConverter {

    
        private BookConverter() {
        }

        private static BookDTO basicEntity2DTO(BookEntity entity) {
            if (entity != null) {
                BookDTO dto = new BookDTO();
                dto.setId(entity.getId());
                dto.setName(entity.getName());
                dto.setDescription(entity.getDescription());
                dto.setImage(entity.getImage());
                dto.setIsbn(entity.getIsbn());
                dto.setPublicationDate(entity.getPublicationDate()); // Nuevo
                return dto;
            } else {
                return null;
            }
        }

    
        private static BookEntity basicDTO2Entity(BookDTO dto) {
            if (dto != null) {
                BookEntity entity = new BookEntity();
                entity.setId(dto.getId());
                entity.setName(dto.getName());
                entity.setDescription(dto.getDescription());
                entity.setImage(dto.getImage());
                entity.setIsbn(dto.getIsbn());
                entity.setPublicationDate(dto.getPublicationDate()); // Nuevo
                return entity;
            } else {
                return null;
            }
        }
    ...
    }
```

De igual manera, se agrega la línea que realiza el mapeo del nuevo atributo entre entidad al dto para el método de tipo ref. Este método se realiza para enviar los datos de una entidad en una relación maestro detalle o de referencia, por lo tanto cada vez que una entidad diferente a Book que tenga relación con ésta traerá solamente el id, name, image y publicationDate, no traerá los demás atributos.

``` java
    public abstract class BookConverter {

    
        ...
        public static BookDTO refEntity2DTO(BookEntity entity) {
            if (entity != null) {
                BookDTO dto = new BookDTO();
                dto.setId(entity.getId());
                dto.setName(entity.getName());
                dto.setImage(entity.getImage());
                dto.setPublicationDate(entity.getPublicationDate());  //Nuevo

                return dto;
            } else {
                return null;
            }
        }

        ...
    }

```
## FrontEnd
Los cambios en el FrontEnd consisten en agregar objetos a los campos del modelo del módulo a modificar (cellPhone, artwork, app, etc) para esto vaya al archivo modulox.mod.js. Para nuestro caso modificamos el módulo book el cual se encuentra en la siguiente ubicación: 

`mp-books/MarketPlace.web/src/main/webapp/src/modules/book/book.mod.js`

En este archivo, en el modelo del objeto Book se debe agregar la información correspondiente a la fecha de publicación como se muestra en el siguiente fragmento de código: 

``` javascript
    (function (ng) {
        var mod = ng.module('bookModule', ['ngCrud']);

        mod.constant('bookContext', 'books');

        mod.constant('bookModel', {
            fields: [{
                    name: 'name',
                    displayName: 'Name',
                    type: 'String',
                    required: true
                }, {
                    name: 'description',
                    displayName: 'Description',
                    type: 'String',
                    required: true
                }, {
                    name: 'image',
                    displayName: 'Image',
                    type: 'Image',
                    required: true
                }, {
                    name: 'isbn',
                    displayName: 'ISBN-10',
                    type: 'String',
                    required: true
                },{
                    name: 'publicationDate',  <!--  Nuevo  -->
                    displayName: 'Publication Date',
                    type: 'Date',
                    required: true
                }]});
    })(window.angular);
```
Finalmente, se realiza _Clean and Build_ al proyecto padre de la aplicación y se ejecuta el proyecto mp-books.web con Glassfish 4. Cómo book es un recurso reservado sólo para proveedores, en nuestro caso se autentica como proveedor y nos dirigimos al recurso **/#/book**. Una vez allí puede observar que el nuevo atributo, para nuestro caso _publicationDate_ ya está en la galería. 

[Despliegue con PublicationDate](https://drive.google.com/file/d/0B6OEE7egY7XkTXlNVUNuUW9TdHc/view)

Para el ejemplo se creó un nuevo libro (Ilona llega con la lluvia) en donde el formulario ya tiene el campo PublicationDate de tipo calendario.  

[Creacion PublicationDate](https://drive.google.com/file/d/0B6OEE7egY7XkZFlBVDktbVJDQVE/view?usp=sharing)

Una vez registrado el libro se verifica que el valor del nuevo atributo se haya persistido en la base de datos, para nuestro caso la tabla Bookentity ahora contiene una columna llamada publicationDate y el nuevo registro del libro Ilona llega con la lluvia.

[BD PublicationDate](https://drive.google.com/file/d/0B6OEE7egY7XkOVJHaGhrSmY3WUE/view?usp=sharing)
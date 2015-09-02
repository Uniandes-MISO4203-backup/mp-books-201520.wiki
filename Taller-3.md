## Objetivos
El propósito de este taller es que el estudiante pueda familiarizarse con la arquitectura del proyecto agregando la funcionalidad de ver las reseñas de un producto del catálogo.


##Desarrollo
En el contexto del MarketPlace de libros se desea agregar reseñas para cada libro que pertenece al catálogo de productos. Para esto usted debe realizar los siguientes pasos:

###Backend

* Adicionar en la entidad de libro - BookEntity la relación uno a muchos (one to many) hacia las reseñas o reviews junto con sus métodos get y set.

``` java
        @OneToMany(mappedBy = "book", cascade = CascadeType.ALL, orphanRemoval = true)
        private List<ReviewEntity> reviews;
        public List<ReviewEntity> getReviews() {
           return reviews;
        }

        public void setReviews(List<ReviewEntity> reviews) {
            this.reviews = reviews;
        }
```
    
   


* Crear la entidad ReviewEntity
``` java
        package co.edu.uniandes.csw.marketplace.entities;

        import javax.persistence.Entity;
        import javax.persistence.GeneratedValue;
        import javax.persistence.Id;
        import javax.persistence.ManyToOne;


        @Entity
        public class ReviewEntity {
    
        @Id
        @GeneratedValue(generator = "Review")
        private Long id;
        private String name;
        private String description;
        private String source;
    
        @ManyToOne
        private BookEntity book;

        public Long getId() {
        return id;
        }

        public void setId(Long id) {
        this.id = id;
        }

        public String getName() {
        return name;
        }

        public void setName(String name) {
        this.name = name;
        }

        public String getDescription() {
         return description;
        }

        public void setDescription(String description) {
        this.description = description;
        }

        public String getSource() {
          return source;
        }

        public void setSource(String source) {
         this.source = source;
        }

        public BookEntity getBook() {
         return book;
        } 

        public void setBook(BookEntity book) {
        this.book = book;
        }
    }
```
* Crear el DTO para Review
``` java
        package co.edu.uniandes.csw.marketplace.dtos;


        public class ReviewDTO {

        private Long id;
        private String name;
        private String description;
        private String source;
        private BookDTO book;

        public Long getId() {
        return id;
        }

        public void setId(Long id) {
         this.id = id;
        }

        public String getName() {
         return name;
        }

        public void setName(String name) {
         this.name = name;
        }

        public String getDescription() {
         return description;
        }

        public void setDescription(String description) {
         this.description = description;
        }

        public String getSource() {
         return source;
        }

        public void setSource(String source) {
         this.source = source;
        }

        public BookDTO getBook() {
         return book;
        }

        public void setBook(BookDTO book) {
         this.book = book;
        }
        }
```
* Crear el converter para Review
``` java
        package co.edu.uniandes.csw.marketplace.converters;

        import co.edu.uniandes.csw.marketplace.dtos.ReviewDTO;
        import co.edu.uniandes.csw.marketplace.entities.BookEntity;
        import co.edu.uniandes.csw.marketplace.entities.ReviewEntity;
        import java.util.ArrayList;
        import java.util.List;

        public class ReviewConverter {

            public ReviewConverter() {
            }
    
            /**
             * @param entity
             * @return
             * @generated
             */
            public static ReviewDTO refEntity2DTO(ReviewEntity entity) {
                if (entity != null) {
                    ReviewDTO dto = new ReviewDTO();
                    dto.setId(entity.getId());
                    dto.setName(entity.getName());
                    dto.setDescription(entity.getDescription());
                    dto.setSource(entity.getSource());

                    return dto;
                } else {
                    return null;
                }
            }

            /**
             * @param dto
             * @return
             * @generated
             */
            public static ReviewEntity refDTO2Entity(ReviewDTO dto) {
                if (dto != null) {
                    ReviewEntity entity = new ReviewEntity();
                    entity.setId(dto.getId());

                    return entity;
                } else {
                    return null;
                }
            }

            /**
             * @generated
             */
            private static ReviewDTO basicEntity2DTO(ReviewEntity entity) {
                if (entity != null) {
                    ReviewDTO dto = new ReviewDTO();
                    dto.setId(entity.getId());
                    dto.setName(entity.getName());
                    dto.setDescription(entity.getDescription());
                    dto.setSource(entity.getSource());

                    return dto;
                } else {
                    return null;
                }
            }

            /**
             * @generated
             */
            private static ReviewEntity basicDTO2Entity(ReviewDTO dto) {
                if (dto != null) {
                    ReviewEntity entity = new ReviewEntity();
                    entity.setId(dto.getId());
                    entity.setName(dto.getName());
                    entity.setDescription(dto.getDescription());
                    entity.setSource(dto.getSource());

                    return entity;
                } else {
                    return null;
                }
            }

             /**
                  * @generated
                  */
                 public static ReviewDTO fullEntity2DTO(ReviewEntity entity) {
                     if (entity != null) {
                         ReviewDTO dto = basicEntity2DTO(entity);
                         return dto;
                     } else {
                         return null;
                     }
                 }

                 /**
                  * @generated
                  */
                 public static ReviewEntity fullDTO2Entity(ReviewDTO dto) {
                     if (dto != null) {
                         ReviewEntity entity = basicDTO2Entity(dto);
                         return entity;
                     } else {             
                         return null;
                     }
                 }

                 /**
                  * @generated
                  */

                 public static List<ReviewDTO> listEntity2DTO(List<ReviewEntity> entities) {
                     List<ReviewDTO> dtos = new ArrayList<ReviewDTO>();
                     if (entities != null) {
                         for (ReviewEntity entity : entities) {
                             dtos.add(basicEntity2DTO(entity));
                         }
                     }
                     return dtos;
                 }

                 /**
                  * @generated
                  */
                 public static List<ReviewEntity> listDTO2Entity(List<ReviewDTO> dtos) {
                     List<ReviewEntity> entities = new ArrayList<ReviewEntity>();
                     if (dtos != null) {
                         for (ReviewDTO dto : dtos) {
                             entities.add(basicDTO2Entity(dto));
                         }
                     }
                     return entities;
                 }

                 /**
                  * @generated
                  */
                 public static ReviewEntity childDTO2Entity(ReviewDTO dto, BookEntity parent){
                     ReviewEntity entity = basicDTO2Entity(dto);
                     entity.setBook(parent);
                     return entity;
                 }

                 /**
                  * @generated
                  */
                 public static List<ReviewEntity> childListDTO2Entity(List<ReviewDTO> dtos, BookEntity parent)
                  {                                                                                  
                    List<ReviewEntity> entities = new ArrayList<ReviewEntity>();
                          if (dtos != null) {
                              for (ReviewDTO dto : dtos) {
                                  entities.add(childDTO2Entity(dto, parent));
                              }
                          }
                          return entities;
                      }
                  }
```

###Frontend
* Adicionar el botón “Reviews” en cada producto del catálogo y realizar el llamado a la función que visualiza los reviews en la pantalla. Para esto en el archivo product.ctrl.js adicione el siguiente objeto en el array this.recordsActions:

``` javascript
            this.recordActions = {
                  ...,
                  reviews: {
                    displayName: 'Reviews',
                    icon: 'list',
                    class: 'info',
                    fn: function (record) {
                        bookSvc.api.get(record.book.id).then(function (data) {
                            self.detailsMode = true;
                            $scope.bookRecord = data;
                        });
                    },
                    show: function () {
                        return !self.detailsMode;
                      }
                    }};
                  }
```
* Observe que la característica **fn** del objeto reviews define la función que se debe ejecutar al realizar click sobre el botón de reviews del catálogo. Para este cas, la función realiza el llamado al servicio de libro para obtener un libro según el id asociado. Cuando el servidor devuelva satisfactoriamente el objeto libro, la función pone el modo **detailsMode **en funcionamiento y guarda el objeto del libro en el $scope.

* Adicionar el div que visualizará los Reviews dentro del template del catalogo. En el siguiente enlace usted puede ver la implementación del template.
[Div para ver Reviews](https://drive.google.com/file/d/0B16v0tvBKbHkQUpWZzJCZGVDdjg/view?usp=sharing)                  
     
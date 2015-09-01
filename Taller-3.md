## Objetivos
El propósito de este taller es que el estudiante pueda familiarizarse con la arquitectura del proyecto agregando la funcionalidad de ver las reseñas de un producto del catálogo.


##Desarrollo
En el contexto del MarketPlace de libros se desea agregar reseñas para cada libro que pertenece al catálogo de productos. Para esto usted debe realizar los siguientes pasos:

###Backend

* Adicionar en la entidad de libro - BookEntity la relación uno a muchos (one to many) hacia las reseñas o reviews junto con sus métodos get y set.

        @OneToMany(mappedBy = "book", cascade = CascadeType.ALL, orphanRemoval = true)
        private List<ReviewEntity> reviews;
        public List<ReviewEntity> getReviews() {
           return reviews;
        }

        public void setReviews(List<ReviewEntity> reviews) {
            this.reviews = reviews;
        }
    
   


* Crear la entidad ReviewEntity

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
* Crear el DTO para Review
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

* Crear el converter para Review

###Frontend
* Adicionar el botón “Reviews” en cada producto del catálogo y realizar el llamado a la función que visualiza los reviews en la pantalla.
* Adicionar el div que visualizará los Reviews dentro del template del catalogo.
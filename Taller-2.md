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


## Backend
### Creación de NamedQuery - @NamedQuery
Una NamedQuery es una consulta estática definida que ayuda a mejorar la organización del código mediante la separación de las cadenas de consulta JPQL desde el código Java. De igual manera, namedQuery refuerza el uso de parámetros de consulta en lugar de incrustar literales dinámicamente en la cadena haciendo consultas más eficientes.

Para este caso usted debe crear una NamedQuery dentro del archivo ProductEntity, tal como se muestra en el siguiente código:

``` java
    @Entity
    @NamedQueries({
        @NamedQuery(name = "Product.getByBookName", query = "select u from ProductEntity u WHERE UPPER(u.book.name) like :name"),
        @NamedQuery(name = "Product.getCheaperProduct", query = "select u from ProductEntity u WHERE u.book.id = :idBook order by u.price") })
```


Observe que el arreglo NamedQueries puede tener varias NameQuery asociadas a la entidad respectiva. La NameQuery añadida es “Product.getCheaperProduct” y tiene como query la siguiente expresión:
“select u from ProductEntity u WHERE u.book.id = :idBook order by u.price”
donde u hace mención al objeto de productEntity a retornar,
:idBook es el id del libro,
y order by u.price ordena de menor a mayor precio los elementos encontrados.

Para mayor información sobre cómo elaborar consultas JPA: 

* http://docs.oracle.com/javaee/6/tutorial/doc/bnbtg.html

* http://www.tutorialspoint.com/jpa/index.htm 


### Definición del método de persistencia para getProductCheaper()

Dentro del archivo de persistencia de Producto, usted debe crear un método que reciba el nombre del libro, realice la configuración del parámetro de entrada idBook (id del libro) y posteriormente realice la ejecución del namedQuery. A continuación se muestra el código para la definición del método getProductCheaper() de la clase ProductPersistence
``` java
    public ProductEntity getCheaperProduct (Long idBook){
        try{
            Map<String, Object> params = new HashMap<String, Object>();
            params.put("idBook",idBook);
            List<ProductEntity> list = new ArrayList<ProductEntity>();
            list = executeListNamedQuery("Product.getCheaperProduct",params);
            return list.get(0);
            } catch(NoResultException e){
                return null;
            }
        }

```


Nota: Todas las clases de persistencia heredan de la clase abstracta CrudPersistence que contiene los métodos básicos para las transacciones CRUD a la base de datos y también se encuentran definidos los métodos :

executeSingleNamedQuery(“nombre NamedQuery”, parámetros): Para consultas que retornan un sólo elemento.

executeListNamedQuery(“Nombre NamedQuery, parámetros”): Para consultas que retornan una lista de elementos.

Para ejecutar el NamedQuery definido anteriormente, el cual va a retornar una lista de productos, usted debe usar el método executeListNamedQuery()  y como parámetros el nombre del namedQuery a ejecutar y los parámetros de la consulta. Como se puede dar cuenta el objeto params es una instancia de un HashMap de tipo String - Object, el cual en la siguiente línea de su declaración realiza la configuración de los valores respectivos. La ejecución de la consulta retorna una lista ordenada de menor a mayor y luego sólo se selecciona el primer elemento de la lista (el menor) para después retornarlo.


### Agregar método en el archivo de lógica que hace la invocación a la persistencia.

En el archivo ProducLogic usted debe realizar un método que reciba el id del libro y realice la invocación al método de la persistencia creado en el anterior paso. Para esto usted debe realizar la siguiente invocación, tal como se muestra en el siguiente código:
``` java
    public ProductDTO getCheaperProduct(Long idBook){       
        return ProductConverter.fullEntity2DTO(persistence.getCheaperProduct(idBook));
    }
```


### Exponer método en la interfaz IProductLogic

Finalmente, es necesario exponer el método a la interfaz IProductLogic, ya que los servicios RESTful se van a comunicar directamente con ésta interfaz. Por lo anterior usted debe exponer el método tal como se muestra en el siguiente código. Tenga presente que la variable de entrada es idBook.

``` java
    public interface IProductLogic { 
       . . . 
       public ProductDTO getCheaperProduct(Long idBook);
    }
```

### Agregar servicio RESTful para retornar libro más económico

Usted debe ir a la clase de especificación de los servicios RESTFul para la entidad Product (ProductService). En esta clase usted debe crear un método getCheaperProduct. Este método debe tener las anotaciones @GET y  @Path(“/cheapest/{id: \\d+}”). La anotacion @GET indica que el método relacionado responde a peticiones GET de HTTP y @Path indica que el método responde a la url .../products/cheapest/:id. El siguiente código muestra un ejemplo de la implementación del servicio getCheapestProduct el cual simplemente llama al método expuesto en la interfaz anteriormente creada.

``` java
    @GET
    @Path("/cheapest/{id: \\d+}")
    public ProductDTO getCheapestProduct(@PathParam("id") Long idBook) {
        return productLogic.getCheaperProduct(idBook);
    }
```
## Front-End

Los cambios a realizar en el frontend son:

### Agregar el botón Find Cheaper en el template de catálogo.

Para esto usted debe ubicar el template asociado al catálogo de libros product.tpl.html, el cual es un template no genérico localizado en el módulo product del proyecto Web,  tal como se puede ver en la figura.

[Localización templates](https://drive.google.com/file/d/0B6OEE7egY7XkNVhvUy1CVzE4VEE/view?usp=sharing)

Al abrir el template product.tpl.html usted puede observar la estructura del catálogo de libros. Esta estructura consta de una directiva para las posibles alertas que se deseen desplegar, un div con la estructura html para visualizar un producto del catálogo, el cual con la ayuda de los comandos de AngularJS como ng-repeat puede replicar éste código en ejecución tantas veces como productos existan en la base de datos y finalmente existe un div que contiene la directiva de paginación de los productos. La figura 3 muestra la distribución del template product.tpl.html.

[Detalle template](https://drive.google.com/file/d/0B6OEE7egY7XkMlhjM3Z1alVOZTQ/view?usp=sharing)

Usted debe agregar el botón find Cheaper, para esto agregue un nuevo objeto al array RecordsActions desde el controlador productCtrl ubicado en el archivo product.ctrl.js. Observe que actualmente, ya existe una declaración para el array y contiene el objeto addToCart, por lo tanto, usted debe adicionar un nuevo elemento al array tal como se muestra en el siguiente ejemplo:
``` javascript
               var self = this;
               ...
               this.recordsActions = [ 
               {
                    name: 'findCheaper',
                    displayName: 'Find cheapest',
                    icon: 'search',
                    class: 'warning',
                    fn: function (record) {
                            return self.findItem(record);
                    },
                    show: function () {
                        return true;
                    }
              }
            ]
```
En el template product.tpl.html dentro de la zona que estructura la visualización del producto, existe la siguiente declaración para pintar botones dinamicamente:

``` html
          <p class="text-center">
                <button ng-repeat="(key, action) in ctrl.recordActions" id="{{$parent.$index}}-{{key}}-btn"                 class="btn btn-{{action.class || 'default'}} btn-sm" ng-show="action.show()" ng-click="action.fn(record)"><span class="glyphicon glyphicon-{{action.icon}}"></span> {{action.displayName}}</button>
          </p>

```

La anterior declaración pinta tantos botones como recordActions en el controlador productCtrl existan. Para este caso se pintarán los botones Add to Cart y Find Cheaper, los cuales fueron definidos en el controlador productCtrl.

Asociar el evento click del botón anterior a una función que realice el llamado al servicio.

Una vez usted adicione el botón Find Cheaper, es necesario asociar a éste la función a realizar cuando se realice un evento de click. Para esto si observa la figura 9, donde se define las características del botón, existe la característica fn, la cual contiene la función a ejecutar una vez se realice el click, para este caso la función realiza un llamado a la función findItem(record) definida en el controlador productCtrl.  

La función findItem recibe el record actual(producto seleccionado) y realiza el llamado al servicio  findItem definido en el archivo product.svc.js. El servicio findItem realiza un llamado GET (ver documentación restangular ) hacia el recurso cheapest donde se envía el id del libro a consultar por medio de un pathParam. Una vez el servicio cheapest entrega una respuesta, la función findItem del controlador realiza la sobreescritura del atributo records del scope por el producto más económico y se visualiza en el catálogo. A continuación se muestra la implementación para la función en el controlador y para la función del servicio.

``` javascript
    //Product.ctrl.js
    this.findItem = function(record){
               svc.findItem(record.book.id).then(function(book){
                   $scope.records = [];
                   $scope.records.push(book);
               });
    };
```

``` javascript
    //Product.svc.js
    mod.service('productService', ['CrudCreator','productContext', function(CrudCreator, context){
            CrudCreator.extendService(this, context);
            this.findItem = function(idBook){
                return this.api.one('cheapest', idBook).get();
            };
     }]);
```
### Verificación de la funcionalidad

Una vez realizado los anteriores pasos usted debe hacer Clean and Build del proyecto Maven MarketPlace (Proyecto Padre) y luego ejecutar el proyecto MarketPlace.web con Glassfish. 
**Nota:** Para verificar el correcto funcionamiento del servicio usted puede agregar dos productos asociados a un mismo libro pero con diferente proveedor y diferente precio.  Tal como se muestra en la siguiente figura, debe existir por lo menos dos productos asociados al mismo libro y de diferente proveedor.

[Despliegue book cheaper](https://drive.google.com/file/d/0B6OEE7egY7XkVW5mUHM4Q3A0TDg/view?usp=sharing)

Al hacer click en el botón find cheaper de cualquiera de los productos el MarketPlace debe mostrarle al usuario el producto más económico para el libro seleccionado. 

[Resultado](https://drive.google.com/file/d/0B6OEE7egY7XkaFdNSXBKSDZkVjg/view?usp=sharing)
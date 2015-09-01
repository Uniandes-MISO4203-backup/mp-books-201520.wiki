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

Si es la primera vez que está haciendo este proceso seguramente va a tener un error sobre la configuración de _stormpath_ y _shiro_. Para resolver este problema debe realizar los siguientes pasos: 

1. Crear cuenta en Stormpath
2. Generar la llave (API KEY)  para que  Shiro se conecte con Stormpath
3. Crear en Stormpath la aplicación
4. Crear en Stormpath los grupos que maneja la aplicación 

### Crear cuenta en Stormpath

Para crear una cuenta en Stormpath usted debe:

`Registrase`: ingresar a https://api.stormpath.com/register y completar el registro. La confirmación del registro será enviada a su correo electrónico.

Ingresar a la consola de administración de Stormpath  https://api.stormpath.com/login. Una vez autenticado usted puede ver el siguiente Dashboard

[Stormpath](https://drive.google.com/file/d/0B6OEE7egY7XkTU5MVEtFekw2cEU/view?usp=sharing)

### Generar la llave (API KEY)  para que  Shiro se conecte con Stormpath

* Ingresar al  link Manage API KEYS
* Crear API Key .
* Descargar la llave apiKey.properties en una ubicación segura en su computador. Nota: Para las aplicaciones del curso,  el directorio por defecto es C:\.stormpath\apiKey.properties. Si cambian este directorio deben cambiar la configuración en el archivo shiro.ini

### Crear en Stormpath la aplicación

Para cada proyecto usted debe crear una aplicación. 

Una vez creada la Aplicación, usted puede hacer click en ésta y se abrirá un menú con una descripción, nombre y URL REST de la aplicación, tal como se muestra en la figura 3. Nota: Tenga presente la URL REST, ya que ésta se necesita en la configuración a realizar en el archivo shiro.ini.

[APP stormpath](https://drive.google.com/file/d/0B6OEE7egY7XkakNBLUZnZ2htaFk/view?usp=sharing)


### Crear en Stormpath los grupos que maneja la aplicación 

Los grupos creados en StormPath son los roles para la aplicación. Por ejemplo, para el actual proyecto usted debe crear dos grupos:

* user y provider (en el caso de las aplicaciones mp-cellphone, mp-usedvehicles, mp-longplay)
* user y artists (en el caso de la aplicación mp-art)
* user y developer (en el caso de la aplicación mp-app)

Ejecute la aplicación y seleccione la opción Login y Register para adicionar clientes o provedores. La figura 4 muestra el formulario de registro de usuarios. Nota: Stormpath hace las validaciones del formulario respecto al nivel de seguridad de la contraseña la cual debe tener por lo menos un número, una mayúscula y una longitud de 8 caracteres. 

[Registro usuarios](https://drive.google.com/file/d/0B6OEE7egY7XkS1lUclRxZFhDaG8/view?usp=sharing)
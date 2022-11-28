## Pool de Datos pseudo-aleatorio (Dinámico)

### Ejecución de pruebas Generación pseudo-aleatoria

Para ejecutar los escenarios se requiere realizar una instalación limpia de Ghost

* Ghost 3.41.1
  ```bash
  docker stop ghost_3.41.1
  docker rm ghost_3.41.1
  docker run -d -e url=http://localhost:2368 -p 2368:2368 --name ghost_3.41.1 ghost:3.41.1
  ```
Posteriormente en la carpeta de cypress ejecutar el comando
  ```bash
  npm run test:pseudo-random
  ```
Esto ejecutará automáticamente y en el orden requerido los test pseudo-aleatorios. Si se presenta algún problema también es posible ejecutar los test individualmente utilizando la interfaz gráfica de cypress mediante el comando:
```bash
npm run open
```
Los archivos de pruebas pueden encontrarse en la carpeta cypress/e2e/pseudoRandom, es importante que se ejecute primero el test pa00-register que es el que realiza el registro del usuario

### Estrategia utilizada para la implementación de los escenarios

Para la generación de datos pseudo-aleatorios identificamos los tipos de datos más utilizados en los formularios de Páginas, Entradas y Etiquetas de la aplicación de Ghost, en la siguiente lista se enumeran los hallazgos:

* Títulos
* Descripciones
* Fechas
* URLs
* Colores en formato Hex

Con esta información realizamos la creación de un schema en Mockaroo para generar un pool de datos basado en las características de los formularios de la aplicación

![image](https://user-images.githubusercontent.com/90536777/203899195-37226565-4f9f-429c-baab-4a217c45669c.png)

Posteriormente creamos un API que nos permita exponer los datos y obtenerlos desde cualquier aplicación

![image](https://user-images.githubusercontent.com/90536777/203899316-942bae0b-37a0-46fd-a896-c9f428fd6dd5.png)

Para integrar los datos en las pruebas E2E de Cypress, utilizamos la función fetch de javascript que nos entrega una lista de objetos, de la cual seleccionamos uno al azar y almacenamos los datos en una variable para que puedan ser consumidos desde la ejecución de las pruebas. El valor obtenido para las pruebas es dinámico, lo que significa que en cada ejecución se obtiene un valor diferente al anterior.

```javascript
let randomPool;
    (async function () {
        try {
            const response = await fetch(`https://my.api.mockaroo.com/ghost_pseudo_random.json?key=ee6cfdb0`);
            let  responseJson = await response.json();
            randomPool = getRandomPool(responseJson);
        } catch (error) {
            throw error
        }
    })().catch( e => { console.error(e) })
```
Finalmente, hacemos el llamado de los valores que deseamos ingresar a las pruebas a través del nombre del atributo que definimos previamente en el schema de Mockaroo

```javascript
randomPool['single_word']
randomPool['bad_string']
```

Con esta estrategia se definieron 30 escenarios que pueden visualizarse en el [Documento de Escenarios de generación de datos](https://uniandes-my.sharepoint.com/:x:/g/personal/j_garay_uniandes_edu_co/ER_QXl0DOlNJi0rSzdDqt2sBU0MXkYkpILBUVfa7qYhQ1g?e=X4vKGq) y para cada escenario se construyó un archivo de pruebas en cypress, estos archivos pueden visualizarse en la [siguiente ubicación](https://github.com/garayurbina-uniandes/pruebas-e2e-grupo4/tree/s7-pseudo-random/cypress/cypress/e2e/pseudoRandom)


## Datos aleatorios

### Ejecución de pruebas generación aleatoria

Para ejecutar los escenarios se requiere realizar una instalación limpia de Ghost. En este caso las pruebas aleatorias necesitan tener Ghost corriendo en dos puertos diferentes, en uno de ellos se ejecutan las pruebas de registro e inicio de sesión y en el otro se ejecutan las pruebas de creación de página.

Para las pruebas de creación de página es necesario realizar un login exitoso, es por esto que al incio de cada una de estas pruebas se hace un login con datos definidos,el usuario con el login se crea al inicio de la ejecución del todas las pruebas aleatorias.

* Instalación nueva de Ghost versión 3.41.1 accesible desde el puerto 2372 y 2373.
  ```bash
  docker run -d -e url=http://localhost:2372 -p 2372:2368 --name ghost_3.41.1_register ghost:3.41.1
  docker run -d -e url=http://localhost:2373 -p 2373:2368 --name ghost_3.41.1_page ghost:3.41.1
  ```
Posteriormente en la carpeta de cypress ejecutar el comando
  ```bash
  npm run test:random
  ```
Esto ejecutará automáticamente y en el orden requerido los test aleatorios. Si se presenta algún problema también es posible ejecutar los test individualmente utilizando la interfaz gráfica de cypress mediante el comando:
```bash
npm run open
```
Los archivos de pruebas pueden encontrarse en la carpeta cypress/e2e/random, es importante que se ejecute primero el test al-a-register-user que es el que realiza el registro del usuario utilizado en las pruebas de creación de página.

### Estrategia utilizada para la implementación de los escenarios

Para la generación de datos aleatorios identificamos los tipos de datos más utilizados en los formularios de Páginas, Entradas y Etiquetas de la aplicación de Ghost, en la siguiente lista se enumeran los hallazgos:

* Títulos
* Descripciones
* Fechas
* URLs
* Colores en formato Hex

Para generar los datos de una forma aleatoria en las categorías mencionadas anteriormente se utiliza la librería [Faker.js](https://fakerjs.dev/api/) versión 7.6.0. Para generar el dato basta con importar la libreria faker y llamar la categoría de datos que se necesita.

```import { faker } from '@faker-js/faker';

const randomName = faker.name.fullName(); // Rowan Nikolaus
const randomEmail = faker.internet.email(); // Kassandra.Haley@erich.biz
```

(Código tomado de la documetación de Faker)

Con esta estrategia se definieron 33 escenarios que pueden visualizarse en el [Documento de Escenarios de generación de datos](https://uniandes-my.sharepoint.com/:x:/g/personal/j_garay_uniandes_edu_co/ER_QXl0DOlNJi0rSzdDqt2sBU0MXkYkpILBUVfa7qYhQ1g?e=X4vKGq) y para cada escenario se construyó un describe que tiene un id de pruebas en cypress distribuidos en varios archivos, estos archivos pueden visualizarse en la [carpeta del repositorio](https://github.com/garayurbina-uniandes/pruebas-e2e-grupo4/tree/main/cypress/cypress/e2e/random)

## Pool de Datos a priori

### Ejecución de pruebas con generación de datos a priori

Para la generación de datos, se usó la página Moockaru y se descargó el dataset en formato JSON, éste se encuentra en la carpeta: `cypress/cypress/e2e/aPriori/data`.

Para la ejecución los escenarios se requiere realizar una instalación limpia de Ghost de la versión 3.41.1.

* Instalar Ghost v3.41.1
  ```bash
  docker stop ghost_3.41.1
  docker rm ghost_3.41.1
  docker run -d -e url=http://localhost:2368 -p 2368:2368 --name ghost_3.41.1 ghost:3.41.1
  ```
* Posteriormente debemos ubicarnos en la carpeta `cypress` del proyecto
  ```bash
  cd cypress
  ```
* Y luego ejecutar el comando para correr los respectivos tests
  ```bash
  npm run test:apriori
  ```
* En caso de presentar error, es posible ejecutar los test manualmente desde la interfaz de Cypress, para esto se debe ejecucar el siguiente comando:
  ```bash
  npm run open
  ```
  En caso de correr los test de forma manual es necesario primero ejecutar el test `ap01-register-valid-data.spec.cy` en una instalación limpia de ghost para poder realizar el registro de la cuenta a usar en los tests.

### Estrategia utilizada para la implementación de los escenarios

Para la generación de datos se utilizo la herramienta Mockaroo, en esta ocasión se utilizón un pull de datos genérico trantando de abarcar todas las posibilidad en cuanto a cantidad de datos que puede recibir los campos de los formulario relacionado a las entidades de Post, Login y Registro en Ghost. Se usaron diferentes tipos de datos string usando varias configuraciones y haciendo uso de las funcionalidades de Mockaroo, también se redujo la posibilidad de generar datos vacíos a 0% con el objetivo de evitar errores con Cypress ya que éste no acepta este tipo de datos, para reemplazar esto se hizo uso de la funcion clear() para emular campos vacíos. Las propiedades definidas fueron las siguientes.

* stringValid
* stringBig
* stringNaughty
* title
* text
* blank
* pastDate
* futureDate
* words
* email

Con estas propiedades definidas se pasó a la configuración de un schema en Mockaroo y la generación de un pool con 500 registros el cual se descargó en formato JSON para ser usado en las pruebas. El archivo JSON puede ser encontrado en la [siguiente ubicación](https://github.com/garayurbina-uniandes/pruebas-e2e-grupo4/blob/main/cypress/cypress/e2e/aPriori/data/apriori.json).

![image](https://user-images.githubusercontent.com/111406550/204198250-d476ee43-95da-4e9f-ac6c-5bc2dbc2e488.png)

Para hacer uso del JSON generado se uso el siguiente código con el fin de carga el archivo completo y tomar un objeto de forma aleatoria para usar en el test.

```javascript
    let dataPool;
    try {
        const data = require('./data/apriori.json'); // Cargar archivo
        dataPool = data[Math.floor(Math.random() * data.length)]; // Acceder a un posición de Array de forma aleatoria y asignar a la variable dataPool
        console.log(dataPool)
    } catch (error) {
        console.log('That did not go well.')
        throw error
    }
    dataPool['words'] // Ej: Acceso a un propiedad específica
```

Con esta estrategia se definieron 29 escenarios que pueden visualizarse en el [Documento de Escenarios de generación de datos](https://uniandes-my.sharepoint.com/:x:/g/personal/j_garay_uniandes_edu_co/ER_QXl0DOlNJi0rSzdDqt2sBU0MXkYkpILBUVfa7qYhQ1g?e=X4vKGq) y para cada escenario se construyó un archivo de pruebas en cypress, estos archivos pueden visualizarse en la [siguiente ubicación](https://github.com/garayurbina-uniandes/pruebas-e2e-grupo4/tree/feature/alex/cypress/cypress/e2e/aPriori)


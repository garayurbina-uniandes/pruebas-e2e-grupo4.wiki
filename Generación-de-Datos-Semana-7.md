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



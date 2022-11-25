## Pool de Datos pseudo-aleatorio (Dinámico)

Para la generación de datos pseudo-aleatorios identificamos los tipos de datos más utilizados en los formularios de la aplicación de Ghost, con esta información realizamos la creación de un schema en Mockaroo

![image](https://user-images.githubusercontent.com/90536777/203899195-37226565-4f9f-429c-baab-4a217c45669c.png)

Posteriormente creamos un API que nos permita exponer los datos y obtenerlos desde cualquier aplicación

![image](https://user-images.githubusercontent.com/90536777/203899316-942bae0b-37a0-46fd-a896-c9f428fd6dd5.png)

Para integrar los datos en las pruebas E2E de Cypress, utilizamos la función fetch de javascript que nos entrega una lista de objetos, de la cual seleccionamos uno al azar y almacenamos los datos en una variable para que puedan ser consumidos desde la ejecución de las pruebas. El valor obtenido para las pruebas es dinámico, lo que significa que en cada ejecución se obtiene un valor diferente al anterior.



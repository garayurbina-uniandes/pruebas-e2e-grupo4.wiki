# Semana 7

Estrategias de generación de datos:
https://github.com/garayurbina-uniandes/pruebas-e2e-grupo4/wiki/Generaci%C3%B3n-de-Datos-Semana-7

## Mockaroo

Pros​ | Contras​
-- | --
Fácil de utilizar, permite generar datos rápidamente,  apropiada para escenarios que requieran pruebas con grandes volúmenes de datos​ | Requiere la creación de una cuenta para su uso​
Permite generar datos de acuerdo con numerosos formatos y tipos que se asemejan a datos de escenarios del mundo real.​ | No se garantiza que los datos sean únicos lo que puede dar lugar a escenarios repetidos​
Permite realizar integraciones con API Rest y bases de datos SQL, lo que le da gran versatilidad para su uso en diferentes contextos​ | No es posible generar datos con una cantidad específica de caracteres de forma simple​
Permite personalizar los datos que se van a generar para acoplarlos mejor a los escenarios de prueba​ | ​

</div>

## Faker JS

Pros​ | Contras​
-- | --
Gran variedad de tipo de datos que permiten llenar diferentes componentes de entrada en los formularios​ | Los datos generados por faker.js no son reales, por lo que es posible que no representen con precisión los datos que se encontrarían en un escenario del mundo real.​
Fácil implementación, lo cual permite al desarrollador realizar integración en la codificación de las pruebas​ | Faker.js es una herramienta de terceros, por lo que no siempre se garantiza que esté actualizado o que funcione con las últimas versiones​
Buena documentación, permitiendo buscar la correcta implementación de los diferentes tipos de datos que maneja Faker​ | ​

</div>

# Semana 6

[Video de resultados de la semana](https://uniandes-my.sharepoint.com/:v:/g/personal/j_garay_uniandes_edu_co/ET11JKL63VFAgTzPO2Sd4aoBCD22LodX56W8l8cOJoDm4w?e=Shyjpx)

# Pros y Contras de Herramientas E2E Utilizadas

## BackstopJS

| Pros | Contras |
| -----| --------|
| Permite generación de capturas de pantalla en navegadores en modo headless |  No tiene interfaz gráfica todas las interacciones deben realizarse a nivel de código fuente         |
| Permite comparar y resaltar diferencias entre las capturas  | Requiere conocimiento de Javascript, no es posible ejecutar instrucciones en otros lenguajes de programación    | 
| Es una herramienta de código abierto lo que permite que todo el que la necesite pueda utilizarla o contribuir a su desarrollo     | Soporte únicamente para ejecutar pruebas sobre el navegador Chrome, para otros navegadores se apoya en otras librerías como Playwright    | 
| Contiene ayudas para la generación de reportes, no es necesario construirlo desde cero | Definir el oráculo para la comparación de imágenes puede ser complejo ya que el criterio suele cambiar dependiendo de los pasos y escenarios ejecutados, por lo general se requiere la presencia de una persona que evalúe si las diferencias son válidas o no. |
| Permite la ejecución de scripts pre captura con Puppeteer o ChromyJS para automatizar interacciones durante las pruebas | |

## ResembleJS

| Pros | Contras |
| -----| --------|
| Librería independiente de node que no requiere de canvas ni otras librerías binarias | No tiene interfaz gráfica todas las interacciones deben realizarse a nivel de código fuente |
| Es una herramienta de código abierto lo que permite que todo el que la necesite pueda utilizarla o contribuir a su desarrollo       | Requiere conocimiento de Javascript, no es posible ejecutar instrucciones en otros lenguajes de programación
| Permite la generación de reportes en formato HTML, se puede personalizar el reporte al gusto del programador | La estrucutura del reporte debe configurarse enteramente mediante código HTML y CSS, no incluye plantillas ni ayudas adicionales
| Al tratarse de una librería pequeña brinda gran flexibilidad y es posible integrarla con facilidad a numerosos proyectos 

## Kraken
| Pros | Contras |
| -----| --------|
| Permite definir escenarios de prueba y ejecutarlos en web y mobile   | Las dependencias que usa están desactualizadas lo que genera conflictos al intentar usar nuevas funcionalidades de las librerías embebidas |
| Permite ejecutar pruebas en paralelo definiendo usuarios en los archivos feature | En código no está tipada, por lo que no se puede saber que estructura tienen algunas funcionalidades, ni que reciben como parámetro o devuelven  |
| Permite conectar ejecución de pruebas con diferentes usuarios, de manera que cuando una prueba termine o alcance un paso deseado, se inicie la prueba siguiente | Poca o inexistente documentación |
| Comparado con Cypress, tiene mayor estabilidad en la ejecución de las pruebas, no se presentan errores aleatorios o esporádicos | Está construido sobre librerías de Javascript que evolucionan muy rápido sobre el tiempo, requiere un gran esfuerzo de soporte para mantenerse al día |

## Cypress
| Pros | Contras |
| -----| --------|
| Interfaz gráfica que ayuda identificar los diferentes componente de una pagina web con sus respectivos id y clases    | No se encontró la posibilidad del uso de dos navegadores al mismo tiempo para ejecutar pruebas |
| Integración con IDE lo que permite tener ayudas para completar código y asegurar que la sintaxis es correcta | No soporta manejo y ejecución de múltiples pestañas en el navegador web |
| Cypress toma capturas de pantalla de cada paso que ejecuta, lo que permite al ingeniero automatizador seguir de cerca la ejecución de las pruebas | Soporta únicamente Javascript para la codificación de casos de prueba |
| No requiere el uso de sentencias wait, el framework tiene la capacidad de esperar por la ejecución de las sentencias      | No tiene soporte para los navegadores Internet Explorer y Safari por el momento |
| El framework asegura que el elemento a seleccionar esté visible mediante la función de scroll automático | |
| Documentación extensiva y completa de cada uno de los comandos de la API | |


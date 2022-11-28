## Estrategia Aleatoria

Para la estrategia aleatoria se utilizó faker Js generando los datos en el momento de la ejecución de la prueba, puede ver los casos en la wiki en el documento de los 120 casos.

## Estrategia A priori
Pool de datos A-priori: Para esto, se creó en el archivo cypress/integration/common/DataPool.js el objeto dataDict con datos predefinidos para su uso en las pruebas que se encuentran alojadas en el archivo cypress/integration/APriori.feature. La creación de estos datos de prueba se realizaron a demanda de los tests según se iba requiriendo.

## Estrategia Dinámica

Para esto, se creó en el archivo cypress/integration/common/DataPool.js el objeto randDict que define funciones de Faker-js para generar datos aleatorios, siendo complementados con la definición del paso "I put {string} on the {string} element" definido en el archivo spec.
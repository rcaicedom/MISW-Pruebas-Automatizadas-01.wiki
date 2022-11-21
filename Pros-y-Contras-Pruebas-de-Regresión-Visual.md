Nota: Para realizar las tareas de la semana del proyecto utilizamos Resemble JS
## Pros y Contras ResembleJS
|Pros|Contras|
|---|---|
|Rapidez en la ejecución de pruebas| Requiere de intervención humana para la generación de reportes |
| Bastante documentación disponible online|
|Configuración sencilla|  |
| No tiene muchas dependencias| |
| | Al comparar muchas imagenes genera un error.|

Nota:
## Pros y Contras BackstopJS
|Pros|Contras|
|---|---|
|Consideramos que los resultados de las pruebas tienen la posibilidad de ser más precisos| Requiere intervención humana para confirmación de resultados |
| Configuración sencilla|Tiene de base puppeteer y por tanto los analisi solo se pueden correr en browser chrome|
| Rapidez en la ejecución de pruebas |

Nota: En un caso en cypress al añadir la linea de tomar screenshot salen errores timeout y al igual que con kraken al añadir la funcion que toma screens de forma personalizada generan errores de time out y por tanto los test no llegan a ser exitosos, al retirarlo, funcionan con normalidad, cabe resaltar que esto en MAC con procesador Intel para ambos casos. 
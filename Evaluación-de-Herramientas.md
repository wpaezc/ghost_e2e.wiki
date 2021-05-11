# Evaluación de Playwright
### Pros

- Tiene soporte para correr las pruebas en multiples browsers
- Es de rápida ejecución y menos propensa a fallos
- Al ser soportado por Microsoft, los issues reportados activos son mucho menores a Cypress
- No requiere tantas dependencias para su uso
- Tiene soporte para Typescript
- Se puede elegir un Test Runner como Mocha o Jest, te permite flaxibilidad.

### Contras

- Muy dificil de hacer debug de un error en el momento exacto, depende mucho de hacer screenshots
- Se requiere mucho tiempo configurando el proyecto para tener un estandar, por ejemplo donde van los screenshots.
- Para _assertions_ o _expectations_ toca instalar otra libreria como Jest o Mocha.
- A diferencia de Cypress, toca correr cada test de forma individual, por defecto no existe una forma de correr todo el test suite.
- No tiene un archivo de configuración, toca implementarlo.
- No tiene un patrón de uso de carpetas para organizar los tests.

# Evaluación de Kraken
### Pros

- Facilita el uso del patrón Give/When/Then
- Al usar Cucumber(Gherkin), se puede encontrar documentación sobre eso.
- Al usar Selenium, se puede encontrar documentación sobre la herramienta.
- Permite documentar los escenarios de prueba en un lenguaje comun a todos los stackeholders.
- Permite crear pruebas donde se requiera intercomunicación entre dos usuarios.

### Contras

- Require la instalación de muchas dependecias. 
- No tiene mucha documentación sobre la herramienta kraken-mobile.
- Las pruebas demoran mucho tiempo en ejecutarse.
- Al tener un entorno de desarrollo para Ruby puede ser trabajoso adaptarse a nuevos desarrolladores.
- Para _assertions_ o _expectations_ toca instalar otra libreria como RSpec o Minitest.
- No se ha podido encontrar documentación de como ejecutar los tests en multiples browsers.
- No te permite escribir mas de un escenario por archivo.
  



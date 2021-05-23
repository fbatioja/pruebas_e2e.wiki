# Descripción estrategias de generación de datos

Se utlizarón las siguientes estrategias para la generación de datos en los escenarios

### Pool de datos a-priori

01. **Generación de fuente de datos**: Se generó para cada módulo un pool de datos con el API de Mockaroo. Cada archivo .json generado se encuentra dentro de la carpeta pruebas_e2e/cypressRepo/cypress/fixtures/

![Pool](https://github.com/fbatioja/pruebas_e2e/blob/main/Documentation/img/Capture.PNG)

02. **Como se integran en los escenarios de pruebas**: Para usar los pool de datos a-priori en los escenarios, en cada archivo de pruebas de la carpeta de integration se obtiene el pool correspondiente. Este se obtiene una sola vez antes del inicio de las pruebas. Por ejemplo, para el módulo POST se agrega la linea que nos permite mapear el pool y luego en cada escenario accedemos al campo que necesitamos. Cada pool de datos provee informacipon tanto valida como invalida que dan lugar a escenarios pisitivos y negativos.

![](https://github.com/fbatioja/pruebas_e2e/blob/main/Documentation/img/Capture3.PNG)

### Pool de datos (pseudo) aleatorio dinámico 

01. **Generación de fuente de datos**: Para cada módulo se consume un pool de datos disponible en linea en Mockaroo (API). Cada módulo dispone de un API personalizado que ofrece datos tanto validos como invalidos para el uso en los escenarios de pruebas. 

02. **Como se integran en los escenarios de pruebas**: En el archivo de LoginPage 
se creó una función que permite acceder al API y obtener la información que cada módulo requiere. Note que el campo dataPoolName se envia desde cada módulo. 

![](https://github.com/fbatioja/pruebas_e2e/blob/main/Documentation/img/Capture4.PNG)

En cada módulo y antes de la ejecución de las pruebas se obtiene el pool con los datos a utilizar y en cada escenario se utiliza como se observa en la siguiente figura. 

![](https://github.com/fbatioja/pruebas_e2e/blob/main/Documentation/img/Pseudo.PNG)

### Escenario aleatorio.

01. **Generación de fuente de datos**: Los datos aleatorios se obtienen al momento de la ejecucupin de cada escenario de prueba. Se ha utilizado la libreria de Faker para le generación de estos datos. 

02. **Como se integran en los escenarios de pruebas**: En cada escenario de prueba, al momento de la ejecución se usa la libreria y se obtiene los datos a necesidad como se ilustra en la siguiente imagen:

![](https://github.com/fbatioja/pruebas_e2e/blob/main/Documentation/img/Capture5.PNG)


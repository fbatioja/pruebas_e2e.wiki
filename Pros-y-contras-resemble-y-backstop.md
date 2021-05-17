## Pros y contras de las dos herramienas

## Resemble:

### Pros

- Economía : No se necesita de grandes recursos computacionales para usarla y es muy fácil de configurar
- Lenguaje de programación: Hace uso de un lenguaje de programación con el que la mayoría de desarrolladores ha tenido algún tipo de acercamiento, que es javascript y el lenguaje de etiquetado HTML
- Instalación: Es muy fácil de instalar y solo hay que instalar dos dependencias Playwright y Resemblejs
- Analisis y comparación de imagenes: La librería ya ofrece las funcionalidades de análisis y comparación de imágenes. Una gran ventaja es que cada ejecución nos genera dentro de la carpeta "results" un directorio cuyo nombre corresponde a la fecha y hora del momento en que ejecuta la prueba y dentro de este directorio se puede ver las imágenes. Esto facilita la busquedad de imagenes 
- Se puede usar a nivel de cada proyecto
- Facilidad de uso. Una vez instalada y configurada dentro de un proyecto, el uso es muy facil, basta con ejecutar el comando "node index.js" todas la veces que se requiera
- Analisis de imagenes. La comparación entre las imágenes se basa en capturar las diferencias de los pixeles de las posiciones equivalentes y mostrarlas en una sola imagen. Esto permite que visualmente una persona pueda encontrar más facil las diferencias

### Contras
- Almacenamiento en disco : En aplicaciones muy grandes con alto número de pruebas se debe tener presente que con cada ejecución se genera una nueva carpeta con las imagenes, el espacio en disco utilizado es significativamente mayor si se compara con backstop que solo conserva el resultado de la última ejecución.
- Reportes: Si bien la herramienta genera las imagenes (after, before, comparatives ) dentro de la carpeta "results", no hay un reporte con el analisis de esta información que sea generado por la herramienta. Resemble cede al desarrollador la responsabilidad de integrar estos resultados con otras herramientas para automatizar la generación de reportes.
- Analisis de imagenes. Dado que la comparación entre las imágenes se basa en capturar las diferencias de los pixeles de las posiciones equivalentes y mostrarlas en una sola imagen, nos marca como diferencias por ejemplo, texto ingresado en inputs en pruebas que utilizan datos aleatorios. Esto represeta un mayor tiempo de analisis a la hora de identificar fallas.

## Backstop:

### Pros

- Economía : No se necesita de grandes recursos computacionales para usarla y es muy fácil de configurar
- Lenguaje de programación: Hace uso de un lenguaje de programación con el que la mayoría de desarrolladores ha tenido algún tipo de acercamiento, que es javascript y el lenguaje de etiquetado HTML
- Instalación: Es muy fácil de instalar y solo hay que instalar una dependencias Backstopjs
- Se puede usar a nivel de cada proyecto
- Facilidad de uso. Una vez instalada y configurada dentro de un proyecto, el uso es muy facil, basta con ejecutar el comando "backstop test" todas la veces que se requiera
- Reportes: La herramienta integra la comparación de imágenes con el manejo de escenarios y su ejecución en un navegador, de tal forma que los reportes son generados de forma automática en un formato sólido de HTML
- Almacenamiento en disco : Cada vez que ejecuta el comando backstop test, se modifica el archivo index.html que contiene el reporte, ubicado en el directorio html_report para mostrar las nuevas imágenes y sus diferencias. No se conserva información anterior por lo que no es necesario borrar manualmente carpetas con imagenes que ya no se necesitan. Comparado con resemble optimiza el uso del espacio en disco.

### Contras 

- Reportes: Se puede limitar el alcance, dado que se basa en Puppeteer que es una librería que permite automatizar los navegadores de Chrome únicamente.
- Configuración para su uso: Dado que se basa en los pasos de los escenarios de pruebas, se requiere mayor tiempo para dejar lista la prueba y poder capturar y generar el reporte. Para escenarios con un gran número de pasos, puede resultar tediosa la configuración inicial. 


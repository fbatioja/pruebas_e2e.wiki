# Pruebas_e2e

## Funcionalidades a probar:
### 1. Creación de post:
La creación de contenido de tipo publicación es una de las funcionalidades centrales de
Ghost. En esta característica es posible la construcción del post mediante texto plano,
herramientas primarias y herramientas embebidas.
### 2. Creación de página:
La creación de páginas es otra de las funcionalidades centrales de Ghost. En esta
característica es posible la construcción de páginas adicionales en los módulos de
presentación mediante texto plano, herramientas primarias y herramientas embebidas.
### 3. Creación de tag:
Las etiquetas o categorías asociadas a los posts, sirven como mecanismo de búsqueda,
organización y presentación de contenido. En esta característica es posible diligenciar el
formulario de registro de un nuevo tag.
### 4. Invitación de usuarios (staff):
La adición de nuevos miembros que participen de diferentes modos en la construcción,
publicación y gestión de contenido, es otra de las funcionalidades principales de la aplicación
bajo pruebas. En esta característica es posible diligenciar el formulario de invitación de nuevos
usuarios.
### 5. Diseño – sección navegación:
La sección de diseño de navegación permite ordenar y referenciar las rutas asociadas a las
páginas creadas.

## Pros y contras de las dos herramienas

## Ventajas de utilizar Cypres:

- Economía : No se necesita de grandes recursos computacionales para usarla y es muy fácil de configurar 
- Lenguaje de programación: Hace uso de un lenguaje de programación con el que la mayoría de desarrolladores ha tenido algún tipo de acercamiento, que es javascript.
- Ejecución de los escenarios: Se ejecutan de forma sincrona lo que permite tener un mayor control de los eventos
- Facilidad de uso: Cuenta con una interfaz gráfica que aunque es muy sencilla, facilita el uso de la herramienta
- Instalación: Es muy fácil de instalar
- Reportes: Es muy fácil encontrar en donde se nos presenta un error ya que  la vista del navegador se indica la linea de nuestra prueba que presenta falla y va indicando en que parte del escenario de prueba se encuentra. Ademas se tiene un cronometro que permite ver rápidamente cuanto tiempo se tarda cada escenario

## Ventajas de utilizar Kraken:

- Ejecución de los escenarios: Hay un mejor control de los estados 
- Configuración de los escenarios de pruebas. Usa un lenguaje que se asemeja al lenguaje natural (notación Gherkin), por lo que escribir y leer escenarios es sencillo y fácil de interpretar. 
- Reportes: Ofrece en sus reportes una vista rápida de cuantos escenarios pasan y cuantos fallan al final de la ejecución

## Desventajas de utilizar Cypres:

- Ejecución de los escenarios: No hay control de estados completo, en ocasiones al invocar eventos como click sobre un elemento se presenta errores porque el elemento aún no se renderiza.  Se puede mitigar colocando tiempos de espera, pero esto incrementa el tiempo de las pruebas y aun asi no se asegura que coloquemos el tiempo adecuado siempre.

## Desventajas de utilizar Kraken:

- Economía: Requiere mejores recursos computacionales para usarla (espacio) y la configuración para empezar su uso es más compleja que Cypress
- Lenguaje de programación: Al hacer uso de librerías manejadas por Ruby se requiere tener conocimiento en el lenguaje y este no es tan ampliamente conocido, si se compara con Cypress que usa javascript
- Instalación: La herramienta al ofrecer soporte para realizar pruebas tanto en móviles para Android como en aplicaciones web, requiere que se instalen  JDK, SDK, Ruby + DevKit y el driver Chromedriver, ademas de que se configure variables de entorno para su correcto funcionamiento. Todo esto, hace que la instalación de la herramienta sea muy compleja para todos los sistemas operativos. 
- Reportes: Al tener que navegar de carpeta en carpeta para ver el reporte de cada escenario, se hace un poco dificil la lectura de los reportes, además las carpetas que contienen cada reporte se generan con nombres aleatorios, por lo que si se requiere un reportes de una prueba especifica, no es tan facil de encontrar

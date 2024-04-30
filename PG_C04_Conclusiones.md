## Conclusiones aplicaciones de identificación de defectos del grupo 1

Para la realización de esta práctica hemos utilizado las herramientas PMD e Incode. Ambas herramientas están pensadas para detectar defectos y anomalías en el código.

Por un lado esta Incode, que proporciona resultados más generales y específicos según los paradigmas de programación, siendo especialmente útil para analizar la estructura de los paquetes y los errores asociados.

Por otro lado, PMD es una herramienta más robusta, ya que abarca una gama más amplia de tipos de defectos durante el análisis del proyecto.

Es importante señalar que, si bien PMD ofrece una cobertura más amplia, aún requiere de la evaluación del usuario para determinar la relevancia y gravedad de los defectos identificados. Un ejemplo de esto es la presencia de clases completamente comentadas, como en el caso de la clase "RookStructureAnalyzer" del proyecto Black-Widow-chess, que ninguna de las herramientas ha sido capaz de identificar como un defecto.

Por lo tanto, aunque estas herramientas son valiosas para identificar y señalar posibles áreas problemáticas en el código, es esencial complementar su uso con una revisión manual por parte del desarrollador para garantizar la integridad y calidad del software.
## Conclusiones aplicaciones de identificación de defectos del grupo 2

Gracias a esta practica hemos podido ver como detectar los defectos en un código, analizarlos con las herramientas de PMD y de Incode y poder ver donde se encuentran estos defectos. También al utilizar softwares externos nos hemos dado cuenta de que es imposible que un codigo no tenga un defecto de clases, paquetes o métodos ya que es muy complicado tener un código funcional y que cumpla todas las directrices y que no tenga un solo defecto. 

## Conclusiones aplicaciones de identificación de defectos del grupo 3

La identificación de defectos mediante reglas de detección automatizadas no es completamente objetiva y puede generar falsos positivos debido a limitaciones en el análisis y configuración, así como a la complejidad del código. Aunque las métricas de código ayudan a señalar posibles problemas, no siempre coinciden con los resultados de herramientas como InCode o PMD. Un ejemplo sería el defecto message chains que nuestro grupo ha detectado con la herramienta PMD en la clase com.chess.engine.classic.board.boardUtils. A la hora de verificar los valores de las métricas obtenidas con la herramienta SourceMeter debemos de comprobar los valores de las métricas CBO y RPC, en las cuales no detectamos valores anormales.

Estas herramientas, aunque útiles, tienen limitaciones; InCode ofrece una interfaz intuitiva pero puede detectar menos defectos que PMD, que permite la creación y edición de reglas para una detección más precisa.

Es fundamental realizar una evaluación completa que integre análisis automatizados, métricas y revisiones manuales para identificar defectos de manera efectiva y mejorar la calidad del código.

## Conclusiones aplicaciones de identificación de defectos del grupo 4

El uso de herramientas como PMD e InCode para el análisis de datos nos permitió obtener una idea más clara de los diferentes tipos de errores que podrían ocurrir en el código. De este modo, pudimos diferenciar los errores de lógica y sintaxis de las demás anomalías que podrían comprometer la integridad y eficiencia de nuestro programa. Se destaca que, a pesar de que dichas herramientas nos facilitan la identificación de ciertos errores de forma automatizada, algunos pueden quedar fuera de su ámbito de identificación, en ese caso nos dimos cuenta de que una revisión manual del código puede ayudar a obtener este error.



## Conclusión de general convergencia

Analizar los datos en común 
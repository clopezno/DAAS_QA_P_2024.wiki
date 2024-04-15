## Conclusiones intervalos de medidas y valores anómalos del grupo 1

El grupo 1 escogió de tema de análisis juegos en java. Esto doto a cada miembro con libertad para escoger entre muchos proyectos, sin tener ninguno que ser complejo. Esto se ha visto claramente en las distintas medidas tomadas y en los valores anómalos en las que algunas de estas han resultado. En los 4 análisis de los proyectos del grupo 1, queda reflejada la poca complejidad de estos, ya que al tener un único paquete donde estaban todas las clases, algunas de las métricas resultaban iguales en Q1 y Q3, un valor anómalo que no debería ocurrir. Un ejemplo de esto se ve en TLLOC donde las medidas de Q1 y Q3 en los proyectos 2, 3 y 4 son exactamente iguales ya que estos proyectos solo tienen un único paquete.   

![image](https://github.com/clopezno/DAAS_QA_P_2024/assets/114730644/86b81e53-2f7a-45c1-942d-e4ecdac63915)   

Además de esto también vemos que el NA es 0 en todos, lo cual significaría que no hay un solo atributo en los proyectos, este valor anómalo, se debe a como SourceMeter mide los atributos, ya que no mide los atributos de subpaquetes, y en este caso todos los proyectos estaban dividido en subpaquetes.  

![image](https://github.com/clopezno/DAAS_QA_P_2024/assets/114730644/947d24c7-12b0-4b36-aee1-b470fe5e02f2)   

Con todo esto también se nota que uno de los proyectos escogidos es más simple que el resto, con apenas 203 líneas de código. Al ser un proyecto tan simple y corto, el efecto que tiene sobre las medidas ponderadas del resto en comparativa es ínfimo, lo que significa que su análisis tiene un impacto muy pequeño en el del resto del grupo 1, ya que uno solo de los otros proyectos tiene 4331 líneas de código, 21 veces más que el primero.   


 También cabe remarcar que en el análisis realizado por el grupo 1 todas las medias ponderadas se mantienen dentro de los umbrales establecidos a excepción de NM, TLLOC y LCOM5:  
  
![image](https://github.com/clopezno/DAAS_QA_P_2024/assets/114730644/c5206431-3ffa-4e36-a565-ca2d4a403b65) 
![image](https://github.com/clopezno/DAAS_QA_P_2024/assets/114730644/22c941c6-4ce6-40c1-b9a9-1da7f2e20746)

Esto significa, que en general los proyectos seleccionados son correctos a excepción, de esas tres métricas, las cuales nos indican:  
* **NM**: Las clases son demasiado complejas y hacen demasiado por si mismas, es recomendable descomponer la clase en clases más pequeñas y manejables.
* **TLLOC**: Hay demasiadas líneas de código lógico por paquete, es recomendable refactorizar el código para que sea más modular.  
* **LCOM5**: Hay muy poca cohesión dentro de las clases, es recomendable intentar dividirlas en clases más pequeñas y cohesionadas.  
  
Habiendo leído el resto del análisis, podemos justificar las dos primeras vulneraciones de los umbrales, con que los proyectos tienen demasiados pocos paquetes(La mayoría solo 1), lo que hace que sea muy fácil superar los umbrales en el análisis a nivel de paquete.
    
A pesar de algunas medidas anómalas y de la poca complejidad de los proyectos escogidos, se puede llegar a la conclusión de que SourceMeter es una herramienta útil para el análisis de código, que, con un buen conocimiento sobre su uso, puede llegar a suministrar información muy valiosa sobre multitud de proyectos de una manera rápida y concisa, lo que de otra forma llevaría una gran cantidad de tiempo y recursos.   

## Conclusiones intervalos de medidas y valores anómalos del grupo 2

El estudio de las métricas en aplicaciones de microservicios en Java demuestra la efectividad de utilizar análisis estadísticos para evaluar y mejorar la calidad del software. Los resultados indican que existe la convergencia en los cuartiles Q y Q3 para varias métricas como la Complejidad Ciclomatica y el numero de métodos. 

Se puede observar que las características de las métricas pueden variar significativamente dependiendo del tipo de software, en nuestro caso al trabajar con aplicaciones dentro del mismo ámbito podemos ver que la convergencia es muy parecida a pesar de que se traten de herramientas diferentes. 

También hemos de destacar que el proceso de desarrollo influye notablemente en el desarrollo del producto final; utilizando métricas como el tiempo medio entre fallas que nos proporciona una perspectiva mas completa y para mejorar nuestra calidad del software.



## Conclusiones intervalos de medidas y valores anómalos del grupo 3
El grupo D nos hemos centrado en proyectos dedicados a la programación y configuración de bots de Telegram en Java. Como podremos apreciar en las métricas, los proyectos elegidos no son super complejos, es más en uno de ellos no podemos contabilizar correctamente las métricas de paquetes, pues solo tenemos uno dando lugar a métricas completamente iguales para ambos percentiles, medias y medianas.
<br>[![Captura.png](https://i.postimg.cc/3NK0qwBp/Captura.png)](https://postimg.cc/njPLjpNc)<br>

Como se ve en la tabla anterior, el proyecto mas pequeño de todos tiene los mismos Q1 y Q3 por lo que concluimos que el número de paquetes que tiene es 1 ya que solo se puede utilizar un valor para calcular los percentiles.

Aunque con este software de cálculo de métricas algunas de ellas sean incorrectas o haya que tener en cuenta asuntos como la estructura de paquetes y el número de los mismos para obtener un análisis correcto, se puede concluir SourceMeter es una buena herramienta con la que trabajar en nuestros proyectos para deteminar si nuestro producto cumole unos determinados estándares de calidad de software. Además es una herramienta relativamente sencilla de usar a nivel básico y con una gran número de posibilidades de configuración a través de archivos xml. Lo que la convierte en una herramienta muy versátil y adptable para cualquier proyecto realizado en los lenguajes de análisis soportados.



## Conclusiones intervalos de medidas y valores anómalos del grupo 4

El equipo 4 seleccionó cuatro productos de software especializados en minería de datos, los cuales exhiben una considerable variabilidad en el número total de líneas de código (TLLOC) que los conforman. El software más extenso alcanza las 340282 líneas de código, mientras que el más compacto cuenta con tan solo 12985 líneas. Para abordar esta disparidad en el cálculo de los intervalos recomendados, se tomó la decisión de realizar una media ponderada de cada cuartil de las métricas. En este enfoque, se asignó mayor peso a los proyectos con una mayor cantidad de líneas de código, con el propósito de equilibrar la influencia de la variabilidad en el tamaño del código en el análisis de las métricas de calidad del software.

La siguiente tabla muestra los umbrales recomendados por la herramienta SourceMeter (fila gris) y los intervalos recomendados calculados mediante la media ponderada (fila amarilla) para las métricas de calidad a nivel de paquete:

![image](https://github.com/JesusGar13/DAAS_QA_P_2024/blob/main/Imagenes/IntervalosRecomendadosPaquete.png)

La siguiente tabla muestra los umbrales recomendados por la herramienta SourceMeter (fila gris) y los intervalos recomendados calculados mediante la media ponderada (fila amarilla) para las métricas de calidad a nivel de clase:

![image](https://github.com/JesusGar13/DAAS_QA_P_2024/blob/main/Imagenes/IntervalosRecomendaosClases.png)

La siguiente tabla muestra los umbrales recomendados por la herramienta SourceMeter (fila gris) y los intervalos recomendados calculados mediante la media ponderada (fila amarilla) para las métricas de calidad a nivel de método:

![image](https://github.com/JesusGar13/DAAS_QA_P_2024/blob/main/Imagenes/IntervalosRecomendadosMetodos.png)

Para analizar si convergen los estadísticos Q1 y Q3 en los distintos proyectos de minería de datos que hemos seleccionado, primero se calculó el rango interquartílico (IQR) para cada métrica en cada proyecto. El IQR se obtiene restando el tercer cuartil (Q3) del primer cuartil (Q1). Luego, este IQR se dividió entre el rango de los datos para cada métrica y proyecto. Este proceso permite evaluar la dispersión relativa de los datos en relación con su amplitud total y determinar si los valores de Q1 y Q3 convergen o no en los diferentes proyectos de minería de datos seleccionados.

La siguiente tabla muestra los porcentajes de convergencia de cada métrica a nivel de paquete de cada uno de los proyectos:

![image](https://github.com/JesusGar13/DAAS_QA_P_2024/blob/main/Imagenes/ConvergenciaPaquete.png)

La siguiente tabla muestra los porcentajes de convergencia de cada métrica a nivel de clase de cada uno de los proyectos:

![image](https://github.com/JesusGar13/DAAS_QA_P_2024/blob/main/Imagenes/ConvergenciaClase.png)

La siguiente tabla muestra los porcentajes de convergencia de cada métrica a nivel de método de cada uno de los proyectos:

![image](https://github.com/JesusGar13/DAAS_QA_P_2024/blob/main/Imagenes/ConvergenciaMetodo.png)

Si calculamos el IQR y lo dividimos entre el rango de los datos, es decir, la diferencia entre el valor máximo y el mínimo, obtenemos un porcentaje. Si este porcentaje es bajo (por debajo del 25%), indica que las medidas de Q1 y Q3 convergen.
Al revisar nuestros datos, observamos que prácticamente ningún porcentaje calculado supera el 25%, y la mayoría son muy bajos. Esto sugiere que nuestros cuartiles tienden a converger.

Con esto podemos concluir que los valores de las métricas de calidad de software pueden variar dependiendo del tipo de software que se esté analizando ya que los diferentes tipos de software tienen diferentes requisitos y características, lo que puede influir en cómo se aplican estas métricas y en los valores que se obtienen. Por todo ello, SourceMeter es una herramienta muy poderosa que ofrece análisis exhautivos y recomendaciones precisas, mejorando la calidad y mantenibilidad del código de forma eficiente.

## Conclusiones intervalos de medidas y valores anómalos del grupo 5
El grupo 5 nos hemos centrado en el análisis de videojuegos, cada integrante del grupo ha escogido un juego cualquiera de GitHub, y cada proyecto es de diferente tamaño en el número total de líneas de código (TLLOC), desde 512 hasta 8816 líneas de código el más extenso.  

A continuación analizaremos los resultados de las métricas de paquete, de clase y de método.

En cuanto a las métricas de clase.
![image](https://github.com/clopezno/DAAS_QA_P_2024/assets/118168519/5b35e52a-2a26-4dab-ba58-3124293a73f8)

David muestra valores extremadamente altos en WMC y TLLOC, lo que indica una complejidad significativa y un gran volumen de código, respectivamente. Esto podría sugerir que algunas clases son particularmente complejas o grandes, lo cual podría ser un indicador de código difícil de mantener o entender.
Borja y Alberto presentan valores más bajos en la mayoría de las métricas, lo que sugiere clases más simples o con menos responsabilidades. Esto podría interpretarse como una señal de un diseño más modular o limpio.
Pablo tiene valores moderados en comparación con los otros, lo que indica un equilibrio en el uso de la herencia (DIT) y una diversidad en la funcionalidad de las clases (NM).

Datos anómalos que podemos observar, los valores extremadamente altos en WMC y TLLOC para David son anómalos en comparación con los otros proyectos. Esto podría deberse a clases particularmente grandes o complejas que podrían beneficiarse de una refactorización para mejorar la mantenibilidad y comprensibilidad del código.

En cuanto a las métricas de paquetes.
![image](https://github.com/clopezno/DAAS_QA_P_2024/assets/118168519/6f60fca6-bed0-4cff-ab82-c77154869bdd)

David no tiene atributos en sus paquetes, con un rango de 1 a 3 clases y un número de métodos que varía de 6,25 a 18,75. El total de líneas de código lógico es constante en 1022, lo que indica que el tamaño del código no varía entre los cuartiles.
Borja, similar a David, no tiene atributos en sus paquetes, pero tiene un rango más amplio de clases (2,5 a 7,5) y un número de métodos que varía de 12,75 a 38,25. El total de líneas de código lógico es constante en 512.
Pablo, tampoco tiene atributos ni clases en el primer cuartil, pero en el tercer cuartil tiene hasta 11 clases, con un número de métodos que varía de 4 a 61. El total de líneas de código lógico varía significativamente de 272 a 4256, lo que indica una gran variabilidad en el tamaño del código.
Alberto, tampoco tiene atributos ni clases en sus paquetes, con un número de métodos que varía de 0 a 7. El total de líneas de código lógico es constante en 1063.

Datos anómalos que podemos que encontrar, Pablo muestra una 
variabilidad significativa en TLLOC (272 a 4256), lo que es anómalo en comparación con los otros proyectos. Esto podría indicar que algunos paquetes en el proyecto de Pablo son mucho más grandes o complejos que otros, o que hay una distribución desigual del código entre los paquetes. También lo anómalo puede ser los demás proyectos ya que con los valores obtenidos en TLLOC vemos que los otros tres proyectos solo tienen un paquete, donde se encuentran todas las clases.

En cuanto a las métricas de métodos.
![image](https://github.com/clopezno/DAAS_QA_P_2024/assets/118168519/35c23804-9fda-4353-b1ed-7952afe14fd0)

David, muestra una variabilidad significativa en McCC (2 a 22) y en TLLOC (5 a 28), lo que indica que algunos métodos son mucho más complejos y largos que otros.
Borja, presenta una menor variabilidad en McCC (1 a 3) y TLLOC (3 a 10), sugiriendo métodos generalmente más simples y cortos.
Pablo y Alberto, ambos tienen valores bajos y menos variabilidad en McCC (1 a 1) y TLLOC (Pablo: 3 a 6, Alberto: 3 a 4), lo que indica métodos muy simples y de tamaño reducido.

Datos anómalos que podemos que encontrar, David, especialmente en McCC con un Q3 de 22, lo que sugiere que tiene métodos significativamente más complejos. Esto podría ser un indicador de código que necesita ser refactorizado para simplificar su mantenimiento y comprensión. La variabilidad también es notable en TLLOC, con un Q3 de 28, indicando que algunos métodos son considerablemente más largos que la media.

En conclusión, el análisis revela diferencias significativas en la complejidad, el tamaño y la estructura del código entre los proyectos estudiados. David se destaca por tener clases y métodos con una complejidad y longitud considerablemente mayores, lo que sugiere la necesidad de una posible refactorización para mejorar la mantenibilidad. Por otro lado, Borja y Alberto muestran una tendencia hacia un diseño más simple y modular, con clases y métodos menos complejos y más cortos. Pablo presenta una situación intermedia con una variabilidad notable en el tamaño del código de sus paquetes, lo que podría indicar una distribución desigual del código y la necesidad de revisar la modularidad del proyecto.

## Conclusión de general convergencia

Analizar los datos en común 
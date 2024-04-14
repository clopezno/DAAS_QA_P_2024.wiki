## Conclusiones intervalos de medidas y valores anómalos del grupo 1

El grupo 1 escogió de tema de análisis juegos en java. Esto doto a cada miembro con libertad para escoger entre muchos proyectos, sin tener ninguno que ser complejo. Esto se ha visto claramente en las distintas medidas tomadas y en los valores anómalos en las que algunas de estas han resultado. En los 4 análisis de los proyectos del grupo 1, queda reflejada la poca complejidad de estos, ya que al tener un único paquete donde estaban todas las clases, algunas de las métricas resultaban iguales en Q1 y Q3, un valor anómalo que no debería ocurrir. Un ejemplo de esto se ve en TLLOC donde las medidas de Q1 y Q3 en los proyectos 2, 3 y 4 son exactamente iguales ya que estos proyectos solo tienen un único paquete.   

![image](https://github.com/clopezno/DAAS_QA_P_2024/assets/114730644/86b81e53-2f7a-45c1-942d-e4ecdac63915)   

Además de esto también vemos que el NA es 0 en todos, lo cual significaría que no hay un solo atributo en los proyectos, este valor anómalo, se debe a como SourceMeter mide los atributos, ya que no mide los atributos de subpaquetes, y en este caso todos los proyectos estaban dividido en subpaquetes.  

![image](https://github.com/clopezno/DAAS_QA_P_2024/assets/114730644/947d24c7-12b0-4b36-aee1-b470fe5e02f2)   

Con todo esto también se nota que uno de los proyectos escogidos es más simple que el resto, con apenas 203 líneas de código. Al ser un proyecto tan simple y corto, el efecto que tiene sobre las medidas ponderadas del resto en comparativa es ínfimo, lo que significa que su análisis tiene un impacto muy pequeño en el del resto del grupo 1, ya que uno solo de los otros proyectos tiene 4331 líneas de código, 21 veces más que el primero.   

  

A pesar de algunas medidas anómalas y de la poca complejidad de los proyectos escogidos, se puede llegar a la conclusión de que SourceMeter es una herramienta útil para el análisis de código, que, con un buen conocimiento sobre su uso, puede llegar a suministrar información muy valiosa sobre multitud de proyectos de una manera rápida y concisa, lo que de otra forma llevaría una gran cantidad de tiempo y recursos.   

## Conclusiones intervalos de medidas y valores anómalos del grupo 2

El estudio de las métricas en aplicaciones de microservicios en Java demuestra la efectividad de utilizar análisis estadísticos para evaluar y mejorar la calidad del software. Los resultados indican que existe la convergencia en los cuartiles Q y Q3 para varias métricas como la Complejidad Ciclomatica y el numero de métodos. 

Se puede observar que las características de las métricas pueden variar significativamente dependiendo del tipo de software, en nuestro caso al trabajar con aplicaciones dentro del mismo ámbito podemos ver que la convergencia es muy parecida a pesar de que se traten de herramientas diferentes. 

También hemos de destacar que el proceso de desarrollo influye notablemente en el desarrollo del producto final; utilizando métricas como el tiempo medio entre fallas que nos proporciona una perspectiva mas completa y para mejorar nuestra calidad del software.



## Conclusiones intervalos de medidas y valores anómalos del grupo 3




## Conclusiones intervalos de medidas y valores anómalos del grupo 4




## Conclusión de general convergencia

Analizar los datos en común 
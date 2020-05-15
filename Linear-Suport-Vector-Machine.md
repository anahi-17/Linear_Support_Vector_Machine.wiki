### ¿Que es?
SVM o Support Vector Machine es un modelo lineal para problemas de clasificación y regresión
Puede resolver problemas lineales y no lineales y funciona bien para muchos problemas prácticos. 
La idea de SVM es simple: el algoritmo crea una línea o un hiperplano que separa los datos en clases

### Funcion
Suponga que tiene un conjunto de datos como se muestra a continuación y necesita clasificar los rectángulos rojos de las elipses azules (digamos positivos de los negativos). 
Entonces, su tarea es encontrar una línea ideal que separe este conjunto de datos en dos clases (digamos rojo y azul).
<p align="center">
<img width="450"
src=https://miro.medium.com/max/1280/1*VDATmWG1E1ZNg7hdasOh5g.png
raw=true">
</p>

Pero, como notarán, no hay una línea única que haga el trabajo.
De hecho, tenemos líneas infinitas que pueden separar estas dos clases. 
Entonces, ¿cómo SVM encuentra el ideal?
Tomemos algunos candidatos probables y descifremos nosotros mismos.
<p align="center">
<img width="450"
src=https://miro.medium.com/max/1280/1*AMR3v-jCvUMXPUtQskzxmQ.png
raw=true">
</p>
Tenemos dos candidatos aquí, la línea de color verde y la línea de color amarillo.
Es visualmente bastante intuitivo en este caso que la línea amarilla se clasifica mejor. Pero, necesitamos algo concreto para arreglar nuestra línea.
La línea verde en la imagen de arriba está bastante cerca de la clase roja. Aunque clasifica los conjuntos de datos actuales, no es una línea generalizada y en el aprendizaje automático nuestro objetivo es obtener un separador más generalizado.
<p align="center">
<img width="450"
src=https://miro.medium.com/max/1280/1*irg_jfdAar9gfe0j-Q04vQ.png
raw=true">
</p>

### La forma de SVM para encontrar la mejor línea
Encontramos los puntos más cercanos a la línea de ambas clases. Estos puntos se denominan vectores de soporte.
Ahora, calculamos la distancia entre la línea y los vectores de soporte. 
Esta distancia se llama margen. Nuestro objetivo es maximizar el margen. 
El hiperplano para el que el margen es máximo es el hiperplano óptimo.
<p align="center">
<img width="450"
src=https://miro.medium.com/max/1280/1*irg_jfdAar9gfe0j-Q04vQ.png
raw=true">
</p>

Por lo tanto, SVM intenta establecer un límite de decisión de tal manera que la separación entre las dos clases (esa calle) sea lo más amplia posible.
Consideremos un conjunto de datos un poco complejo, que no es linealmente separable.
<p align="center">
<img width="450"
src=https://miro.medium.com/max/1280/1*YY8BOq-WPjRp4QkO1Xoulw.png
raw=true">
</p>

Estos datos claramente no son linealmente separables. No podemos dibujar una línea recta que pueda clasificar estos datos. Pero, estos datos se pueden convertir a datos separables linealmente en una dimensión superior. Agreguemos una dimensión más y llamémosla eje z. Deje que las coordenadas en el eje z se rijan por la restricción,
z = x² + y²
Entonces, básicamente la coordenada z es el cuadrado de la distancia del punto desde el origen. Tracemos los datos en el eje z.
<p align="center">
<img width="450"
src=https://miro.medium.com/max/1280/1*a_TQSZ_H1UOA3BV299qtJQ.png
raw=true">
</p>

Ahora los datos son claramente linealmente separables. Deje que la línea púrpura que separa los datos en una dimensión superior sea z = k, donde k es una constante. 
Como z = x² + y² obtenemos x² + y² = k; 
que es una ecuación de un círculo. 
Entonces, podemos proyectar este separador lineal en una dimensión más alta de nuevo en las dimensiones originales usando esta transformación.
<p align="center">
<img width="450"
src=https://miro.medium.com/max/1280/1*WTg1NgtzaoUoQP7N5HucSA.png
raw=true">
</p>

Por lo tanto, podemos clasificar los datos agregando una dimensión adicional para que se vuelva linealmente separable y luego proyectando el límite de decisión a las dimensiones originales utilizando la transformación matemática.
Ahora que entendemos que la lógica SVM permite definir formalmente el hiperplano.
Un hiperplano en un espacio euclidiano n-dimensional es un subconjunto plano, n-1 dimensional de ese espacio que divide el espacio en dos partes desconectadas.



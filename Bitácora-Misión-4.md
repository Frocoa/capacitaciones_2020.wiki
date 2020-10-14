El objetivo de la misión de esta semana era lograr crear un freno de emergencia para evitar que el duckiebot atropelle a los habitantes de duckietown. Para lograr esto, me fue necesario aplicar los conceptos explicados en la capacitación sobre visión 3D.

En primer lugar, utilizando lo hecho en la misión anterior, tuve que hacer que el duckiebot detecte a los duckies. Luego tuve que calcular la constante "C" multiplicando f*dr, obteniendo un valor de 30,74. Utilizando la fórmula vista en la capacitación (c/p = distancia) conseguí la distancia del bot al duckie aproximada e hice que se activara el freno de emergencia si esta distancia es menor a 0,2.

La mayor dificultad que me encontré a la hora de realizar este desafío fue que me confundí con cual eran las constantes. En un principio me costó entender la manera de calcular "C", pues pensaba que no tenia sentido si se debía calcular usando la distancia real, pero finalmente me di cuenta de que para activar el freno de emergencia debía usar la distancia aproximada y pude seguir avanzando.

Al final logré completar la misión, implementando el freno de emergencia y la luz roja de dramatismo como se puede ver en la siguiente imagen.

![](https://i.ibb.co/n3tWmHc/Patos.png)




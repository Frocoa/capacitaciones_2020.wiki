La misión de esta semana consistió en lograr hacer que el Duckiebot detectara a los patos peatones de la ciudad automáticamente. De momento esta fue la misión que mas tiempo me llevó ya que antes de poder hacer nada tuve que comprender el funcionamiento de varias funciones necesarias para completar el desafío.

Para lograr que se detectaran correctamente los patos primero tuve que mantener en la imagen solamente el rango de color de los Duckies. A continuación tuve que pasar por una mascara de opening (un erode seguido de un dilate) para eliminar el ruido. Por último, para marcar a los Duckies, se debían buscar los blobs mayores a cierto tamaño y encerrarlos con un rectángulo.

La parte mas complicada del desafío fue encontrar los parámetros correctos para crear el rango del color amarillo que detectara el bot ya que todavía me confunde la lógica del modelo de color HSV.

Finalmente el detector me quedó como se muestra en la imagen adjunta:

![](https://i.ibb.co/xLbxB6c/pato.png)


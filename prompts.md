## Primer prompt
### Objetivo
El objetivo de este prompt era obtener una guía para aplicar el fondo de la forma más cercana posible a la referencia dada.

### Prompt exacto
#attachment:index.html #attachment:Pasted Image Explícame de forma simple pero detallada, sin cambiar el código del archivo, cómo puedo crear ese background degradado tal como en la imagen de referencia

### Técnica aplicada
Se le dio contexto del archivo index en el que estaba trabajando y la referencia que debía replicar. No se le dio ningún rol, sino que se le preguntó directamente. El formato de salida se restringe únicamente a código dentro del chat en vez de agregar o modificar contenido del archivo. 

### Respuesta de la IA
La IA respondió que el index ya carga el archivo styles, por lo que es más ordenado generar el estilo desde allí. Sugiere atributos como ´repeating-lineal-gradient´, ´radial-gradient´ y ´linear-gradient´. Dentro de los cuales establece ciertos valores rgba para los colores del gradiente, estos no se conservan ya que se busca usar únicamente los colores establecidos dentro del :root del css

## Segundo prompt

### Objetivo
Conseguir información sobre la aplicación incorrecta de un parámetro de espacio

### Prompt exacto
por qué el atributo mb-7 no funciona? (línea 70) cómo puedo hacer para que funcionen los márgenes (en este caso, bottom), así como también top y en el eje x?

### Respuesta de la IA
La IA explicó que no se aplicaba porque la etiqueta semántica a la que le estaba aplicando el parámetro era una lineal, por lo que había que establecerlo como bloque para que aplicara correctamente esos atributos.
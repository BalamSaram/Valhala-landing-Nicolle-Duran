# Nombre del proyecto
El proyecto diseñado lleva el nombre de Valhala, es una startup de Medellín que uadita la calidad y seguridad del software de pymes latinoamericanas.

## Cómo usarla? 
1. Abre `index.html` en el navegador.
2. Personaliza el nombre, los textos, el aspecto de la ilustración y los espaciados hasta que puedas justificar cada decisión.
3. Comprueba en 375 px y 1440 px. La navegación se desplaza horizontalmente en pantallas estrechas para no depender de JavaScript.
4. Valida el HTML antes de entregar y añade tus capturas, decisiones técnicas y enlaces reales al README de tu repositorio.

## Decisiones técnicas explicadas
- Etiquetas semánticas usadas como `header`, `main`, `section`, `nav` fueron empleadas ya que permiten dar un signifciado, orden y jerarquía al contenido dentro de la página web; adicional a ello, mejoran la navegación asistida.
- El atributo dentro de clases `Grid`es usado para la generación de columnas, permitiendo así una visualización más segmentada y con ello presentar una página con mejor orden.
- Los input contienen el tipo de entrada, especificada como correo, en todo el landing sólo se recibe ese tipo de input; por lo que facilita la identificación de estos.
- La interfaz es responsiv, a partir de las clases de tailwind que permiten establecer paddings o margins al aplicar el atributo sm: o dependiendo del formato que se requiera previo al parámetro.

El framework escogido es Tailwind ya que permite establecer las clases necesarias dentro del mismo archivo html, posibilitando así un mayor orden en los archivos, ya que en el css se centra únicamente la información base del archivo así como las fuentes y colores. Al usar una sola página para el desarrollo del entregable fue más cómodo la implementación de estilos dentro de la misma, a diferencia de bootstrap, al no tener estilos preestablecidos, permite una personalización más libre y sin riesgo a solapamiento de dichos estilos.

## Declaración de uso de IA
Se usó la IA principalmente como guía para añadir estilos; tales como el fondo y organización de las secciones, debido a las etiquetas semánticas como span, algunos atributos de espacio como margin o padding no se aplican, pero esto es debido únicamente a la naturaleza inline de la etiqueta semántica.

## Enlaces al repositorio y al sitio publicado
Enlace al repositorio: https://github.com/BalamSaram/Valhala-landing-Nicolle-Duran.git

Enlace al sitio publicado: https://balamsaram.github.io/Valhala-landing-Nicolle-Duran/


## Mapa de archivos

    prueba-tecnica/
    ├── index.html       estructura y contenido
    ├── css/
    │   └── styles.css   estilos y responsive
    └── README.md        guía, comprobaciones y decisiones
    ├── assets/
    |   └──img/
    |   └──icons/
    └──prompts.md


## Retos encontrados y cómo fueron resueltos

## Capturas en móvil(378px), escritorio (1440px) y del validador W3C.
![texto alternativo](/assets/img/captura%20pequeña.png). ⁠
![texto alternativo](/assets/img/captura%20g.png). ⁠
![](http://fotos.subefotos.com/938ddf0208d64545708b1dc4cfbcab3do.png)
[Acceso a la imagen ampliada aquí](http://fotos.subefotos.com/63a6ed736fdbe8ee75c19c0055f9008fo.png)

##Concepto 

Los grafos circulares son un tipo de redes abstractas o dinámicas que no utilizan una localidad predefinida para posicionar los nodos. Se emplea la técnica de visualización circular donde los nodos son distribuidos alrededor de un círculo. Luego los nodos son unidos mediante los enlaces adecuados. Los nodos independientes forman círculos separados.
Se pueden detectar patrones en forma similar a la técnica de coordenadas paralelas.

*Antecedente histórico*:  El grafo circular posee sus inicios en el siglo XVIII, con el surgimiento de las nuevas formas gráficas para el análisis estadístico y la representación de datos tabulares usando tablas.
Uno de los propulsores de las formas gráficas fue 

##Antecedentes, implementación y parámetros de configuración

 - **Antecedentes**: La clase CircGraph se basa en la clase **VisualStruct**, brindada por el profesor del curso, la cual es la que se emplea como base para generar las formas, por ejemplo, círculos, líneas, etiquetas, entre otros.

 - **Implementación**: La implementación del sistema en Processing define, además de las clases de VisualStruct , se crean las clases **CircGraph** y la clase **Relacion**. Como características se mencionan:

- [class CircGraph] Se definen los componentes que conforman un grafo circular, tales como el nodo, la etiqueta del nodo, la marca con color que indica el tipo de relación con otros nodos, las líneas de relación con otros nodos con color.
Parte del código que muestra la estructura básica de


  > float x,y,l;

  > ArrayList<Relacion> relaciones;

  > ArrayList<String> etiquetasAux;

  > String [] etiquetas;

  > float [][] posiciones;

  > int[] nRelaciones;

  > Group lineas;

![](http://fotos.subefotos.com/cd7349329afc05b44c51b0a15bce8a82o.png)

[Acceso a la imagen ampliada aquí](http://fotos.subefotos.com/cd7349329afc05b44c51b0a15bce8a82o.png)

- [class Relacion] Esta clase define las relaciones que se usan para el grafo. Las relaciones se definen por medio de enlaces que conectan un nodo con otro nodo, o un nodo con varios nodos. Los atributos que implementa la clase **Relacion** son:
       - concepto
       - relacion
       - lista de relaciones.

Se definen como sigue:

  > public Object concepto;
  
  > public Object relacion;
  
  > public Object [] listaRelaciones;

![](http://fotos.subefotos.com/642af5d353391ee8b76db49df3d9e684o.png)

[Acceso a la imagen ampliada aquí](http://fotos.subefotos.com/642af5d353391ee8b76db49df3d9e684o.png)


 - **Parámetros de configuración**
El funcionamiento del sistema se realiza con la definición de los valores que se van presentar en el grafo modificando elementos en el main, creando instancias de la clase **Relacion**.

Ejemplo:

![enter image description here](http://fotos.subefotos.com/d815a920aa79e02d60806c3b34f0040fo.png)

>  ArrayList <Relacion> relaciones = new ArrayList<Relacion>();
  
>  Relacion r01 = new Relacion("Cadena Alimenticia","formada por",new Object[]{"Consumidores","Productores","Agentes degradantes"});

>  Relacion r02 = new Relacion("Consumidores","ejemplos",new Object[]{"Hervívoros","Carnívoros","Omnívoros"});
>  

>  Relacion r04 = new Relacion("Productores","ejemplos",new Object[]{"Fotosintetizadores"});

>  Relacion r06 = new Relacion("Productores","usados por",new Object[]{"Desechos orgánicos"});
>  
>  Relacion r07 = new Relacion("Agentes degradantes","sintetizan",new Object[]{"Desechos orgánicos"});
>  
>  Relacion r10 = new Relacion("Carnívoros","comidos por",new Object[]{"Carnívoros"});
>  
>  Relacion r11 = new Relacion("Omnívoros","comidos por",new Object[]{"Carnívoros"});
>  
>  Relacion r12 = new Relacion("Fotosintetizadores","ejemplos",new Object[]{"Algas","Briofitas","Traqueofitas"});
>  
>  Relacion r13 = new Relacion("Fotosintetizadores","comidos por",new Object[]{"Hervívoros","Omnívoros"});

![](http://fotos.subefotos.com/b9275d4a3a14d73b83a93fcd169d833ao.png)

[Acceso a la imagen ampliada aquí](http://fotos.subefotos.com/b9275d4a3a14d73b83a93fcd169d833ao.png)


Para modificar los valores, se ingresan los valores en instancias de la clase **Relacion** como se mostraron en el ejemplo anterior, o se ingresa una estructura siguiendo el formato expresado a continuación:


>  String [][] edges = new String [][] {{"Esther","Dennis"},{"Esther","Claire"},{"Dennis","George"},{"Dennis","Claire}, {"Claire","Alice"},{"Claire","Frank"},{"George","Frank"},{"Frank","Alice"},{"Alice","Bob"}};
![](http://fotos.subefotos.com/92eb2c60175bde50ffacbbde3d222560o.png)
[Acceso a la imagen ampliada aquí](http://fotos.subefotos.com/92eb2c60175bde50ffacbbde3d222560o.png)

La estructura crea un arreglo de arreglo de strings, en el cual se escribe el tipo de relación que se quiera establecer en el grafo.


Para usar el ejemplo que se definió por parte de los estudiantes se debe cambiar la variable relaciones = relaciones[n], con n={1, 2}, ubicada en la línea 49 del archivo **"main.pde"**
>  ArrayList <Relacion> relaciones = relaciones1; // relaciones1 = ejemplo del profe -- relaciones2 = ejemplo del examen
![](http://fotos.subefotos.com/8a574141cd951054adc66af940562fb4o.png)
[Acceso a la imagen ampliada aquí](http://fotos.subefotos.com/8a574141cd951054adc66af940562fb4o.png)

##Referencia Bibliográfica

[Acceso al Proyecto en *bl.ocks.org*](http://bl.ocks.org/brayanfa07/9e11432d3cae6fd2bb2f0d68ab32b439)

[Para acceder directamente al gráfico generado para el proyecto, dar clic aquí](http://bl.ocks.org/brayanfa07/raw/9e11432d3cae6fd2bb2f0d68ab32b439/)

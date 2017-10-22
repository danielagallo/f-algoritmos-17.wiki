1. **FECHA:** 20/10/2017.
2. **TEMA:** Constructores en Java.
3. **Desarrollo:** 
## ¿Qué es un constructor Java?
Un constructor es un método especial de una clase que se llama automáticamente siempre que se declara un objeto de esa clase.     
Por ser métodos, los constructores también aceptan parámetros.
## Funcionamiento del constructor Java:
Cuando se crea un objeto en java se realiza las siguientes operaciones de forma automática:
* Se asigna memoria para el objeto.
* Se inicializa los atributos de estos objetos con los valores predeterminados por el sistema.
* Se llama al constructor de la clase que puede ser uno entre varios.
## Características de los Constructores:
* Un constructor, tiene el mismo nombre de la clase a la cual pertenece.
* No puede ser Heredado.
* No retorna ningún valor (Ni void), por lo cual no debe especificarse ningún tipo de dato.
* Debe declararse como public, sólo en casos realmente extraordinarios será de otro tipo.
* En una clase puede haber varios constructores con el mismo nombre y distinto número de argumentos es decir se puede sobrecargar.
* Es el primer método que se ejecuta.
* Se ejecuta de forma automática.
## Tipos de Constructores:
* **Constructor por Defecto:** Es un constructor sin parámetros que no hace nada. Los atributos del objeto son iniciados con los valores predeterminados por el sistema.                                       
Este tipo de constructor se lo llama como constructor no-args, ya que no recibe parámetros.
* **Constructor Copia:** Tiene un solo argumento, el cual es una referencia a un objeto de la misma clase que será desde el que queremos copiar.
* **Constructor Común:** Es aquel que recibe parámetros para asignarles valores iniciales a los datos, al crear la instancia, se usa parámetros para inicializar.
4. **CONCLUSIONES:**
* Permiten la visibilidad y modificación de los valores o parámetros de los objetos.
* Poseen niveles de seguridad de los objetos: Publico, Privado y Protegido.
* Los objetos (variables) pueden ser inicializados por el programador o también por defecto los inicializa java (null).
* Un constructor lleva el mismo nombre de la clase.
* Utilizamos constructores para crear objetos. Es la única forma en java.
5. **RECOMENDACIONES:**
* Manipular constructores ya que cuando no se los utiliza un objeto se elimina y libera automáticamente recursos de memoria a través del garbage collector.
* Inicializar las variables para el uso correcto de los objetos a través de los inicializadores que propone java, utilizar para evitar problemas.
* Los constructores se diferencian en su tipo y numero de parámetros.
* Crear al menos un constructor por cada clase.
* Llamar a un constructor desde otro constructor.
6. **BIBLIOGRAFÍA:**    
* http://programandoenjava.over-blog.es/article-32829724.html    
* http://java-white-box.blogspot.com/2013/12/javaplayer-constructores-en-java-que-es.html
* http://www.mundojava.net/definicion-de-constructores-de-una-clase.html?Pg=java_inicial_4_4_5.html
* https://preparandoscjp.wordpress.com/2011/06/08/orientacion-a-objetos-vi-constructores/
7. **ANEXOS:**

**Ejemplo Constructor Copia**

![Constructor java copia](http://4.bp.blogspot.com/-eEktedc_-aM/Up4QiaaZY2I/AAAAAAAAA6U/-Iu1jVi9k_w/s1600/02.jpg)

**Ejemplo Constructor por Defecto**

![Constructor por Defecto](http://1.bp.blogspot.com/-J6nNf6HVCSc/Up4OMGmWFyI/AAAAAAAAA50/CFeHO-y0Cac/s1600/03.jpg)

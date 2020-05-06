## Semana 1, Día 1 (12 de febrero)

Revisamos el programa del curso con el profesor. También repasamos el plan para evacuar el edificio en caso de una emergencia.
Al empezar a ver materia, nos pusimos en grupos de 4 para buscar y escoger 3 conceptos diferentes de la programación orientada a objetos, y así asignar luego a otro grupo uno de los 3 conceptos para investigar su definición. Finalmente, empezamos con la presentación de POO al tratar de describir un objeto.

## Semana 1, Día 2 (14 de febrero)

Empezamos a describir un carro y sus acciones/comportamiento. Es un objeto conformado por varios objetos diferentes. Cada objeto en la vida real tiene atributos y un comportamiento.
Con un queque, empezamos a describir qué ingredientes necesitamos para hacer uno, la relación entre estos objetos y, por ejemplo, si el queque necesita huevos, definir el tipo de huevo que se necesita.
Un paradigma es un ejemplo de un patrón o un modelo; una forma de resolver un problema. En programación, es un estilo fundamental de programación que sirve como una forma de construir estructuras y elementos de programas computacionales. Es cómo el lenguaje ve al mundo.

En el curso nos enfocaremos en 4 paradigmas:
* Funcional: el mundo es modelado a partir de **funciones** matemáticas. Ej: Scheme, Lisp, F#.
* Imperativo: el mundo se modela a partir de pasos, comandos y **estructuras**. Ej: C, C++, PHP.
* Lógico: modela el mundo a partir de axiomas, **reglas** de inferencia y querys. Ej: Prolog.
* Orientado a objetos: modela al mundo a partir de **objetos**. Ej: Java, C++, C#, SmallTalk.
El POO es de los más exitosos porque es el más similar a cómo vemos nosotros al mundo real. Aquí se definen los atributos y el comportamiento de los objetos para resolver un problema específico.

Conceptos importantes de POO:
* Abstracción: **Interpretación** o **representación** no exacta de la realidad. El artista dibuja lo que piensa de la realidad, a pesar de que esa representación no se acerque a la realidad. Estas representaciones omiten detalles para enfocarse y manejar la complejidad de los problemas.
* Encapsulación: En POO, se empaquetan o se envuelven operaciones y métodos en objetos; por lo tanto los objetos tienen la propiedad de **esconder** información. No deja que otros objetos puedan acceder directamente a su información. Se crea una interfaz para definir qué es de uso público y qué información es la que esconde.
* Clase: Es un **molde** que defino cómo debería de verse el objeto, pero no lo define como tal. En un molde de cupcakes se define la forma del queque, pero se puede crear uno de sabores diferentes con el mismo molde. En POO, la clase define los atributos y métodos que el objeto va a tener. Define la forma en la que se va a instanciar un nuevo objeto.
* Atributo: Los atributos son **variables** que están enlazadas al objeto.

La próxima clase se hablará sobre los conceptos de POO que faltaron:
* Método
* Instancia
* Herencia
* Polimorfismo

## Semana 2, Día 3 (19 de febrero)

Conceptos de POO (continuación):
* Método: Permiten hacer cambios en los atributos de un objeto. Definen la interfaz de un objeto. Un carro, por ejemplo, esconde la complejidad de su motor y lo limita a solo interactuar con su interfaz. Los métodos son **mensajes** enviados a un objeto específico.
* Instancia: Es un **objeto** creado a partir de una clase. Objeto e instancia son lo mismo. La instanciación se refiere a la acción de crear un objeto a partir de una clase previamente definida. Cada instancia es una entidad por separado, por lo que modificar a un objeto no modificará al otro. Por lo tanto, los métodos se ejeutan en instancias específicas.
* Herencia: Las clases pueden compartir atributos y métodos haciendo una **jerarquía**, ya que las clases pueden estar relacionadas con otras clases a partir de relaciones de padre-hijo. La clase padre o super clase es la clase que se usa como base para crear clases hijas, derivadas o subclases. Las subclases heredan atributos y métodos de su padre, pero también puede añadir nuevos. La herencia es una buena manera de reutilizar código.
* Polimorfismo: Está muy relacionado con la herencia. Nos permite tratar objetos diferentes como si fueran iguales. Una subclase puede modificar los métodos heredados de su padre (override, sobreescritura). Un método abstracto no tiene los detalles de su implementación. Su opuesto sería el método concreto. Herencia + sobreescritura = polimorfismo.
* Sobrecarga (overload): Cuando una clase mantiene dos o más métodos con el mismo nombre pero distinta función.
* Modularidad: Permite **agrupar** abstracciones (clases) lógicamente relacionadas. Cada grupo es un módulo reutilizable que puede ser usado en diferentes módulos y clases. Esto evita el uso de copy-paste de código que necesite reutilizar. Empaquetar lógica en diferentes módulos es buena práctica. "Divide y vencerás".

_Aquí se termina el tema de paradigma orientado a objetos._

Luego investigamos en grupos diversos temas. A nuestro grupo le asignaron el tema de JDK.

Java: Lenguaje de programación orientada a objetos iniciada en 1991 por Sun Microsystems.
JVM: Máquina virtual de java. Las máquinas virtuales  son simulaciones de entorno que corre en un hardware. En Java, se utiliza para que el mismo código se utilice en diferentes plataformas.
Bytecode: Los programas de Java no están compilados. Al construir un código , en vez de generar un código, genera un Bytecode.
Java API: son paquetes de Java que contienen funcionalidades útiles.
JRE:
JDK: Permite crear programas de Java
IDE: Integrated Development Environment

## Semana 2, Día 4 (21 de febrero)

Repasamos los conceptos de POO con una serie de actividades en grupo. Primero listamos los conceptos lo más rápido posible en un tiempo limitado. Luego tratamos de hacer un poema que incluya todos los conceptos de POO. Finalmente, hicimos figuras de lego que representaran 3 conceptos de POO que escogimos en la pizarra, escogimos un miembro del grupo y, creyendo que el miembro explicaría nuestra figura, ese miembro se pasaba a otro grupo describiendo esa figura.

## Semana 3, Día 5 (26 de febrero)

_Realizamos el quiz 1: Paradigma orientado a objetos_

_Empezamos a ver diagramas de clase y patrones de diseño_

Formas formales de hacer nuestro trabajo
* Metodologías de gestión de proyectos
* Metodologías de desarrollo
* Estándares y frameworks
* Buenas prácticas
* Herramientas
* **Diagrama de clases**
* **Patrones de diseño**

Unified Modeling Language (UML): Lenguaje estándar para escribir planos de software. Da un estándar profesiional para crear artefactos durante el SDLC (Software Development Life Cycle). Notación formal al desarrollo de software para ingenieros en computadores, como los planos para un arquitecto.

Entre 1989 7 1994 habían varios métodos de organización de código; de los que predoinaron 3:
* Booch
* OOSE (Object Oriented Software Engineering)
* OMT (Object Modeling Technique)

Los autores de estos métodos (Booch, Grady, Ivar) crearon UML que fue estrenado en 1996.

Para crear buen software, se crean modelos para:
* Comunicar la estructura deseada y comportamiento de nuestro sistema
* Visualizar y controlar la arquitectura del sistema
* Entender mejor el sistema a construir
* Gestionar el riesgo

Modelar es una técnica de ingenieria bien aceptada que se utiliza en construcciones y arquitectura, electrónica, sociología y economía. Un modelo  es una simplificación de la realidad (abstracción)

UML está compuesto de 3 tipos de modelos:
* Modelo Funcional
* Modelo de Objetos
* Modelo Dinámico

Diagrama de clases: conocido como vista estática, ya que no contiene información de comportamiento dinámico. Captura la estructura  del objeto que incluye toda las estructuras de datos y las operaciones de los datos.
La clase se representa de la siguiente manera:![test](https://raw.githubusercontent.com/GabrielVL/Portafolio-I-2020/master/representacionClase.jpg)

[Relaciones entre clases](https://elvex.ugr.es/decsai/java/pdf/3C-Relaciones.pdf):
* Asociación: descripción de una conexión entre instancias de clases. Se representa con una línea recta.
* Dependencia: relación entre dos elementos modelo. Representado con línea punteada y dirección de flecha.
* Generalización: relación entre una descripción más general y más específica, para herencia y polimorfismo.
* Realización:
* Uso:

Tarea moral: buscar diferencia entre composición y agregación

## Semana 3, Día 6 (28 de febrero)

Tuvimos una tutoría con Eduardo en vez de tener la clase tradicional con Noguera, creando una clase Hilo, Servidor y Cliente para ver sockets con mayor detalle.

## Semana 4, Día 7 (4 de marzo) 
**Nota: las clases se reaunidan a partir de esta semana se reanudan las clases después de la cuarentena el 4/29/2020. Como esta bitácora está en orden cronológico, los apuntes de repaso estarán más abajo**

Cumplimos con la tarea moral; la diferencia entre composición y agregación es que la composición es una relación **fuerte**, lo que hace que el objeto deje de existir o funcionar cuando pierde las relaciones, en cambio en la agregación se mantiene el objeto aunque pierda sus relaciones.

Además, vimos más reclaciones:

Realización: Clases que dependen de otra porque sus detalles los obtiene del padre.

Herramientas de diagrama de clases: Algunos generan el código a partir del diagrama (forward engineering) o generar diagrama desde un código existente (reverse engineering)

Algunas herramientas son: Microsoft Visio, LucidChart (cloud-based), IBM Rational Software Architect, Eclipse plugins, DIA.

### Diseño orientado a objetos

Existe más de una forma de resolver un problema. Este diseño se empieza a hacer cuando el proyecto recibe "greenlight", o sea cuando nos pagan. (buscar "scrum" para planificar proyectos).

Proceso del diseño orientado a objetos:
1. Modelo conceptual: Entender el dominio del problema antes de darle solución y crear un modelo conceptual, en donde se busca crear una imagen general del tamaño del problema
2. Fase de análisis: Una investigación profunda de lo que se necesita hacer. La mayoría del tiempo el cliente no tiene claro lo que quiere, donde se pueden usar historias de usuario, desarrollo en cascada o modelos de desarrollo ágil.
Una historia de usuario es una manera simple de pedir requerimientos. Por ejemplo: Yo como x quiero y para z.
También se puede crear un prototipo, en donde se crea una versión muy básica del sistema o la solución que se quiere construir para mostrarle al usuario cómo se verá el resultado final.
3. Fase de diseño: Fase final del DOO. Se crea el Diagrama de clases en 3 pasos:
     1. Se identifican las clases: Se presta atención a los **sustantivos** de las historias de usuario. No se trata de encontrar todas las clases de  una vez o que todo esté listo al primer intento. Se pueden identificar clases que se quitarán luego
     2. Identificar asociaciones: Se busca como las clases interactúan entre ellas. Al encontrar asociaciones puede que se quiten o creen clases nuevas. Las clases no deben de estar aisladas.
     3. Se identifican atributos y métodos: Sustantivos = clases, adjetivos = atributos, verbos = métodos.

### Patrones de diseño

Un patrón es una regularidad discernible (algo que se repite y se puede entender) en el mundo real o en el diseño humano. Un diseñador experto sabe que no se deben resolver todos los problemas empezando desde 0. No reinventar la rueda. También reutilizan soluciones que se han utilizado en el pasado.
Un patrón de diseño es una solución general reutilizable para un problema recurrente en un contexto de diseño de software. Un patron contiene una descripción de una comunicación de objetos y clases customizadas para resolver un problema general de diseño en un contexto particular.
Un patrón puede ser pensado como buena práctica, una solución probada para un problema.

Historia: EL primer catálogo de patrones de diseño fue recompilado en 1994 por "the gang of four": Erich Gamma, Richard Helm, Johnson, Vlissides. Se recompilaron buenas prácticas conocidas informalmente por muchos ingenieros. Se pueden clasificar por dos criterios: **Propósito y alcance**. El propósito refleja lo que hace el patrón, mientras que el de alcance especifica si un patrón aplica a clases u objetos

Propósito:
     Creacional: Proceso de creación de objetos
     Estructural: aplica composición entre clases u objetos
     Comportamiento: La forma en la que clases u objetos se reparten responsabilidades

Nos dividimos en 6 grupos e investigamos patrones, a mí me fue asignado facade.

## Semana 4, Día 8 (6 de marzo)

_Se realiza quiz 2_

Patrones creacionales:
* Ocultan el proceso en el que crean instancias.
* Encapsula las clases concretas que usa el sistema.

* Singleton: Asegura de que se cree únicamente una instancia por clase. Aplica cuando necesita una instancia por clase.
* Abstract factory: Crea una interfaz para crear familias de objetos relacionados o dependientes sin especificar su clase correcta. Se crea una instancia de un ConcreteFactory que crea objetos con una implementación particular. Se aplica cuando un sistema debe ser independiente de cómo sus productos se crean, componen o representan; o cuando un sistema deba ser configurado con una de múltiples familias de productos.

Patrones estructurales: Se preocupan por cómo las clases y los objetos están compuestos para formar grandes estructuras. Describe formas de componer objetos para realizar nuevas funciones.

* Facade: proporciona una interfaz unificada a una serie de interfaces en un subsistema. Define una interfaz de mayor nivel que hace que un subsistema sea más fácil de usar. Se aplica cuando se quiere proveer una interfaz simple a un subsistema complejo; dar una vista simple por defecto de los subsistemas que es suficientemente bueno para los clientes; cuando existen muchas dependencias entre clientes y las clases de implementación al desacomplar el subsistema de clientes. Consecuancias: provoca bajo acoplamiento entre el cliente y los subsistemas.
* Adapter: hace que dos clases puedan trabajar en conjunto de una forma en la que no podían hacerlo anteriormente. Aplica cuando se quiere usar una clase que ya existe que tiene una interfaz que no es compatible con la clase que se necesita.

Patrones de comportamiento: Trabaja en la asignación de responsabilidades de varios objetos para lograr obtener nuevas funcionalidades.

* Observer: Se tiene una dependencia de una clase a muchas otras, donde si cambia esa única clase se le notifica a las otras clases. Aplica cuando el cambio de un objeto implique cambiar la información de muchos otros, sin saber la cantidad de objetos que se tenga que cambiar. Como consecuencia, se desacopla el subject del observer y soporta comunicaciones masivas; además es complicado conocer qué cambió para el observer.

_Tarea moral: investigar qué es un patrón de arquitectura, específicamente MVC (Model View Controller)_

## Semana 5, Día 9 (11 de marzo)

**Patrones de arquitectura**

La arquitectura involucra definir los componentes del sistema. Los componentes son las piezas del sistema. Antes de que empiece el diseño, los arquitectos de software definen la arquitectura del sistema. La arquitectura está en un nivel más alto que el diseño, por lo tanto los patrones de diseño no se consideeran en esta fase.

**Model-View-Controller:** MVC es uno de los patrones más utilizados para implementar en las interfaces de usuario.
* El **controller** envía comandos al modelo para actualizar el estado del modelo. También puede enviar comandos al view para actualizar la representación del modelo. Contiene la lógica principal de la aplicación y el flujo de la interacción de usuario.
* El **model** almacena los datos del controller y los pone en el view. Cuando los datos cambian, el controller actualiza el modelo. El modelo usualmente representa la tabla de base de datos o otra fuente de data persistente.
* El **view** le pide la información al model para generar un output de la representación del usuario.

_Investigar qué son arreglos, matrices y listas y sus diferencias_

**Abstract Data Type (ADT):** Son abstracciones matemáticas a las que se le asocian una serie de operaciones. Los tipos de datos son lso integers, booleanos, reales, etc. Cuando pensamos en ADTs pensamos en listas, colas, sets y grafos. Como cualquier otro tipo de datos, los ADTs tiene operaciones como add, remove, contains, etc. Las clases pueden ser usadas para implementar ADTs porque permiten esconder los detalles de la implementación. Al hacer operaciones en el ADT solo se llaman métodos de la clase. la soperaciones que esté en el ADT son desición del programador. Cuando se implementa el ADT hay que tener cuidado y no exponer los detalles de la implementación.

## Semana 5, Día 10 (13 de marzo)

_Discutimos la posibilidad de hacer clases virtuales y aplazamos el primer trabajo del portafolio_

* Arreglos: Se declara así: `int[] num = new int[5]` No existe la palabra array para declarar un arreglo. Cambiar el tamaño o insertar algo en un array es costoso, ya que hay que crear otro array con el tamaño nuevo y pasar todos los datos del nuevo. Además, los datos en el array están en orden secuencial en memoria (seguidos).

* Matrices: Se declara así: `int[][] num = new int[5][4]` Puede ser visto como un arreglo bidimensional, o como un arreglo dentro de otro.

* Lista enlazada: Estructura de datos lineal donde cada elemento (nodo) son objetos por separado y no necesariamente están secuencial en memoria. Es una estructura de datos dinámica, ya que el tamaño no es fijo y la lista puede crecer o disminuir cuando quiera. Un nodo contiene un campo de datos que es una referencia a otro nodo; de esta manera se enlazan los nodos. Cada nodo está compuesto de un dato y de una referencia a otro nodo de la lista.
![](http://www.calcifer.org/documentos/librognome/img/lista.png)
Al insertar un nuevo nodo en la lista, primero hago que el nuevo nodo apunte donde queramos y luego que el nodo existente apunte hacia el nodo nuevo.
Para borrar un elemento, Hacemos que el elemento anterior al que queremos borrar apunte a `anterior.next.next()`

## **Inicia la cuarentena el 15 de marzo**

## **Repaso** Semana 4, Día 7 (29 de abril)

Reanudamos el curso con un repaso, empezando desde 2 semanas antes de que empezara la cuarentera (en semana 4). Hablamos un poco de como va a estar modelada la clase virtual

Vimos paradigmas de programación con una sopa de letras y los conceptos de POO con un crucigrama.

## **Repaso** Semana 5, Día 8 (6 de mayo)

El viernes fue libre por el día del trabajador. Acordamos en hacer un kahoot al inicio de cada clase para repasar la materia de la clase pasada.

+ UML, diagrama de clases, sus relaciones
+ diseño orientado a objetos
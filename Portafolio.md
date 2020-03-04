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
* ** Diagrama de clases**
* ** Patrones de diseño**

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
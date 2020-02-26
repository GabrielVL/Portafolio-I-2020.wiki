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
La clase se representa de la siguiente manera:![](data:image/jpeg;base64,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)

[Relaciones entre clases](https://elvex.ugr.es/decsai/java/pdf/3C-Relaciones.pdf):
* Asociación: descripción de una conexión entre instancias de clases. Se representa con una línea recta.
* Dependencia: relación entre dos elementos modelo. Representado con línea punteada y dirección de flecha.
* Generalización: relación entre una descripción más general y más específica, para herencia y polimorfismo.
* Realización:
* Uso:

Tarea moral: buscar diferencia entre composición y agregación
# JavaScript  

## Menú de JavaScript  
- [¿Qué es?](#qué-es)  
- [Historia](#historia)  
- [Características](#características)  
- [Utilidades](#utilidades)  
- [IDEs](#ides)  
- [Frameworks](#frameworks)  
- [Curiosidades](#curiosidades)  
- [Ejemplo de codigos](#Ejemplo-de-codigos)

## ¿Qué es?  
![image](https://github.com/user-attachments/assets/9f62ca3f-11e9-464d-9974-abbb120e2265)

- 📌 Javascript, abreviado comúnmente JS.  
- 📌 Es un lenguaje de programación.  
- 📌 Es el único que entienden de forma nativa los navegadores.  
- 📌 Es un lenguaje que los desarrolladores utilizan para hacer páginas web interactivas, para mejorar la experiencia del usuario, desde la actualización de redes sociales hasta la creación de gráficos interactivos en el navegador.  
- 📌 Es un lenguaje de programación interpretado, dialecto del estándar ECMAScript.  
- 📌 Basado en prototipos, imperativo, débilmente tipado y dinámico.  
- 📌 Es de alto nivel, interpretado y orientado a objetos.  
- 📌 Tradicionalmente se venía utilizando en páginas web HTML para realizar operaciones y únicamente en el marco de la aplicación cliente, sin acceso a funciones del servidor.  
- 📌 Junto al HTML y a CSS, es una de las tres tecnologías esenciales en la producción mundial de webs: la mayoría de los sitios web la emplean y es compatible con todos los navegadores modernos sin necesidad de plug-ins.  



## Historia de JavaScript
![image](https://github.com/user-attachments/assets/07927155-056e-4fea-9c58-5ab03ad67362)


El origen de JavaScript surge a partir de un navegador que actualmente no existe: NetScape. 
  
♣️ 1995 ♣️  
Netscape se dio cuenta de que, cuando tenía algún documento HTML, no podía interactuar con lo que hacía el usuario. Es decir, lo único que podía hacer el navegador era esperar a recibir unos datos y luego enviarlos, a modo de formulario. Además, podía darle ciertos aspectos de diseño, como el alto y ancho, pero con muy poca versatilidad.  
Entonces, fue Brendan Eich, un ingeniero de Netscape Communications, quien desarrolló JavaScript para Netscape. Originalmente se llamaba Mocha, pero luego fue renombrado a LiveScript y finalmente a JavaScript para aprovechar la popularidad de Java.  
El objetivo de JavaScript era añadir interactividad a las páginas web, que en ese momento eran estáticas. Este lenguaje de programación le da muchas más posibilidades a los navegadores. Con JavaScript podemos, por ejemplo, crear controles en la búsqueda de un contenido para que solo devuelva resultados con contenido, no textos vacíos.  
♣️ 1997 ♣️  
JavaScript fue estandarizado por ECMA International como ECMAScript. Esto ayudó a asegurar la compatibilidad entre diferentes navegadores web.  
♣️ 1998 ♣️  
El siguiente momento importante en la historia de JavaScript es la creación del elemento XML HttpRequest por parte de Microsoft en 1998. Este elemento viene a ser el padre de AJAX y nos permite cargar contenido o interactuar con el backend sin tener que volver a cargar la totalidad de la página web.  
♣️ 2000 ♣️  
Douglas Crockford inventó el documento JSON, una forma de estandarizar objetos en JavaScript, y se vio el surgimiento de nuevos frameworks JavaScript como jQuery.  
♣️ 2004 ♣️  
Gmail empezó a utilizar JavaScript e incorporó AJAX masivamente para hacer sus procesos más eficaces.  
♣️ 2006 ♣️  
JavaScript era tan útil que John Resig creó la librería jQuery, que nos permite reducir la complejidad de la sintaxis de JavaScript.  
![image](https://github.com/user-attachments/assets/49c8a0f0-5db5-476c-9587-9d7d6df5e58b)


## Características  
![image](https://github.com/user-attachments/assets/2c0c4756-9b7f-4085-83e4-342bf82122d4)

Las siguientes características son comunes a todas las implementaciones que se ajustan al estándar ECMAScript, a menos que se especifique explícitamente en caso contrario.

✨ **Imperativo y estructurado**  
JavaScript es compatible con gran parte de la estructura de programación de C (por ejemplo, sentencias if, bucles for, sentencias switch, etc.). Con una salvedad: en C, el ámbito de las variables alcanza al bloque en el cual fueron definidas; sin embargo, JavaScript no es compatible con esto, puesto que el ámbito de las variables es el de la función en la cual fueron declaradas. Esto cambia con la versión de ECMAScript 2015, que añade compatibilidad con block scoping por medio de la palabra clave `let`. Como en C, JavaScript hace distinción entre expresiones y sentencias. Una diferencia sintáctica con respecto a C es la inserción automática de punto y coma; es decir, en JavaScript los puntos y coma que finalizan una sentencia pueden ser omitidos.

✨ **Dinámicos**  
**Tipado dinámico**  
Como en la mayoría de lenguajes de scripting, el tipo está asociado al valor, no a la variable. Por ejemplo, una variable `x` en un momento dado puede estar ligada a un número y más adelante, religada a una cadena. JavaScript es compatible con varias formas de comprobar el tipo de un objeto, incluyendo duck typing. Una forma de saberlo es por medio de la palabra clave `typeof`.

✨ **Objetual**  
JavaScript está formado casi en su totalidad por objetos. Los objetos en JavaScript son arrays asociativos, mejorados con la inclusión de prototipos. Los nombres de las propiedades de los objetos son claves de tipo cadena: `obj.x = 10` y `obj['x'] = 10` son equivalentes, siendo azúcar sintáctico la notación con punto. Las propiedades y sus valores pueden ser creados, cambiados o eliminados en tiempo de ejecución. La mayoría de propiedades de un objeto (y aquellas que son incluidas por la cadena de la herencia prototípica) pueden ser enumeradas por medio de la instrucción de bucle `for... in`. JavaScript tiene un pequeño número de objetos predefinidos como son `Function` y `Date`.

✨ **Evaluación en tiempo de ejecución**  
JavaScript incluye la función `eval`, que permite evaluar expresiones expresadas como cadenas en tiempo de ejecución. Por ello se recomienda que `eval` sea utilizado con precaución y que se opte por utilizar la función `JSON.parse()` en la medida de lo posible, pues puede resultar mucho más segura.

✨ **Funcional**  
**Funciones de primera clase**  
A las funciones se les suele llamar ciudadanos de primera clase; son objetos en sí mismos. Como tal, poseen propiedades y métodos, como `.call()` y `.bind()`. Una función anidada es una función definida dentro de otra. Esta es creada cada vez que la función externa es invocada. Además, cada función creada forma una clausura; es el resultado de evaluar un ámbito conteniendo en una o más variables dependientes de otro ámbito externo, incluyendo constantes, variables locales y argumentos de la función externa llamante. El resultado de la evaluación de dicha clausura forma parte del estado interno de cada objeto función, incluso después de que la función exterior concluya su evaluación.

✨ **Prototípico**  
**Prototipos**  
JavaScript usa prototipos en vez de clases para el uso de herencia. Es posible emular muchas de las características que proporcionan las clases en lenguajes orientados a objetos tradicionales por medio de prototipos en JavaScript.  
**Funciones como constructores de objetos**  
Las funciones también se comportan como constructores. Prefijar una llamada a la función con la palabra clave `new` crea una nueva instancia de un prototipo, que heredan propiedades y métodos del constructor (incluidas las propiedades del prototipo de `Object`). ECMAScript 5 ofrece el método `Object.create`, permitiendo la creación explícita de una instancia sin tener que heredar automáticamente del prototipo de `Object`. La propiedad `prototype` del constructor determina el objeto usado para el prototipo interno de los nuevos objetos creados. Se pueden añadir nuevos métodos modificando el prototipo del objeto usado como constructor. Constructores predefinidos en JavaScript, como `Array` u `Object`, también tienen prototipos que pueden ser modificados. Aunque esto sea posible, se considera una mala práctica modificar el prototipo de `Object`.

✨ **Otras características**  
**Entorno de ejecución**  
JavaScript normalmente depende del entorno en el que se ejecute (por ejemplo, en un navegador web) para ofrecer objetos y métodos por los que los scripts pueden interactuar con el "mundo exterior". De hecho, depende del entorno para ser capaz de proporcionar la capacidad de incluir o importar scripts (por ejemplo, en HTML por medio del tag `<script>`). Esto no es una característica del lenguaje, pero es común en la mayoría de las implementaciones de JavaScript.

**Funciones variádicas**  
Un número indefinido de parámetros pueden ser pasados a la función. La función puede acceder a ellos a través de los parámetros o también a través del objeto local `arguments`. Las funciones variádicas también pueden ser creadas usando el método `.apply()`.

**Funciones como métodos**  
A diferencia de muchos lenguajes orientados a objetos, no hay distinción entre la definición de función y la definición de método. Más bien, la distinción se produce durante la llamada a la función; una función puede ser llamada como un método. Cuando una función es llamada como un método de un objeto, la palabra clave `this`, que es una variable local a la función, representa al objeto que invocó dicha función.

**Arrays y la definición literal de objetos**  
Al igual que muchos lenguajes de script, arrays y objetos (arrays asociativos en otros idiomas) pueden ser creados con una sintaxis abreviada. De hecho, estos literales forman la base del formato de datos JSON.

**Expresiones regulares**  
JavaScript también es compatible con expresiones regulares de una manera similar a Perl, que proporcionan una sintaxis concisa y poderosa para la manipulación de texto que es más sofisticada que las funciones incorporadas a los objetos de tipo `string`.

**Extensiones específicas del fabricante**  
JavaScript se encuentra oficialmente bajo la organización de Mozilla Foundation, y periódicamente se añaden nuevas características del lenguaje. Sin embargo, solo algunos motores JavaScript son compatibles con estas características:
- Las propiedades `get` y `set`.
- Cláusulas `catch` condicionales.
- Protocolo iterador adoptado de Python.
- Corrutinas también adoptadas de Python.
- Generación de listas y expresiones por comprensión también adoptadas de Python.
- Establecer el ámbito a bloque a través de la palabra clave `let`.
- Desestructuración de arrays y objetos.
- Expresiones concretas en funciones (`function(args) expr`).
- ECMAScript para XML (E4X).


## Utilidades  
![image](https://github.com/user-attachments/assets/ae3459d8-f970-4582-a8dd-2e4bc52652b8)

## IDEs  

Una de las mejores cosas de JavaScript y de otros lenguajes de script es que **puedes usar cualquier editor de texto** para escribir tu código, siendo incluso suficiente utilizar **Notepad++**.

JavaScript es el **lenguaje de secuencias de comandos del lado del cliente** más popular y es **compatible con todos los navegadores**. Este lenguaje se utiliza para **mejorar la interacción del usuario** con la página web, ofreciendo una experiencia más dinámica y atractiva.

Existen numerosos **IDE de JavaScript** que ofrecen características como la **finalización de código inteligente** y la **validación de errores en tiempo real**. Estas herramientas cuentan con un **verificador y depurador de sintaxis**, lo que permite desarrollar rápidamente aplicaciones JavaScript.

 IDEs Populares para JavaScript

 1. Visual Studio Code
![Visual Studio Code](https://code.visualstudio.com/assets/favicon.ico)
[Visitar sitio oficial](https://code.visualstudio.com/)

Visual Studio Code es un editor de código fuente que ofrece soporte para múltiples lenguajes de programación, incluyendo JavaScript. Cuenta con funcionalidades como depuración integrada, resaltado de sintaxis y una amplia gama de extensiones.

---

 2. WebStorm
![WebStorm](https://www.jetbrains.com/webstorm/favicon.ico)
[Visitar sitio oficial](https://www.jetbrains.com/webstorm/)

WebStorm es un IDE potente para JavaScript y TypeScript que proporciona herramientas avanzadas para el desarrollo web. Ofrece integración con herramientas de control de versiones y frameworks populares.

---

 3. Sublime Text
![Sublime Text](https://www.sublimetext.com/images/favicon.ico)
[Visitar sitio oficial](https://www.sublimetext.com/)

Sublime Text es un editor de texto sofisticado para código, marcado y prosa. Tiene un rendimiento rápido y una interfaz minimalista, junto con características como el control de múltiples selecciones y la paleta de comandos.

---

 4. Atom
![Atom](https://atom.io/favicon.ico)
[Visitar sitio oficial](https://atom.io/)

Atom es un editor de texto de código abierto que permite la personalización a través de paquetes y temas. Ofrece una interfaz amigable y funcionalidades como la colaboración en tiempo real.

---

 5. Eclipse
![Eclipse](https://www.eclipse.org/favicon.ico)
[Visitar sitio oficial](https://www.eclipse.org/)

Eclipse es un IDE extensible que se puede utilizar para desarrollar aplicaciones en JavaScript, entre otros lenguajes. Proporciona un entorno robusto con soporte para herramientas de desarrollo.

---

 6. Brackets
![Brackets](http://brackets.io/favicon.ico)
[Visitar sitio oficial](http://brackets.io/)

Brackets es un editor de código fuente enfocado en el desarrollo web, que proporciona herramientas de edición en tiempo real y una vista previa en vivo.

---

 7. NetBeans
![NetBeans](https://netbeans.apache.org/images/favicon.ico)
[Visitar sitio oficial](https://netbeans.apache.org/)

NetBeans es un IDE popular para el desarrollo de aplicaciones en Java, pero también admite otros lenguajes, incluido JavaScript. Ofrece herramientas de desarrollo y depuración completas.

---

 8. IntelliJ IDEA
![IntelliJ IDEA](https://www.jetbrains.com/idea/favicon.ico)
[Visitar sitio oficial](https://www.jetbrains.com/idea/)

IntelliJ IDEA es un IDE avanzado para el desarrollo en Java, pero también ofrece soporte para JavaScript y otros lenguajes. Es conocido por sus potentes herramientas de refactorización.

---

 9. Notepad++
![Notepad++](https://notepad-plus-plus.org/images/logo.png)
[Visitar sitio oficial](https://notepad-plus-plus.org/)

Notepad++ es un editor de texto gratuito que admite varios lenguajes de programación. Es ligero y ofrece funciones básicas de resaltado de sintaxis y personalización.

---

 10. Repl.it
![Repl.it](https://replit.com/favicon.ico)
[Visitar sitio oficial](https://replit.com/)

Repl.it es un entorno de programación en línea que permite a los usuarios escribir, ejecutar y compartir código en varios lenguajes, incluido JavaScript, directamente desde el navegador.

---

 11. CodePen
![CodePen](https://codepen.io/favicon.ico)
[Visitar sitio oficial](https://codepen.io/)

CodePen es un entorno de desarrollo social para escribir y compartir código HTML, CSS y JavaScript. Es especialmente útil para prototipos y pruebas rápidas.

---

 12. JSFiddle
![JSFiddle](https://jsfiddle.net/favicon.ico)
[Visitar sitio oficial](https://jsfiddle.net/)

JSFiddle es una plataforma en línea que permite a los desarrolladores escribir y compartir código JavaScript, HTML y CSS en un entorno fácil de usar. Ideal para experimentar y colaborar en proyectos.



## Frameworks  
 Principales Frameworks de JavaScript

 1. Angular
![Angular](https://angular.io/assets/images/logos/angular/angular.svg)
[Visitar sitio oficial](https://angular.io/)

Gestado por Google, Angular es uno de los frameworks de JS más potentes, ideal para crear sitios web de una sola página con elementos interactivos. Permite actualizaciones en tiempo real desde diferentes dispositivos, asegurando que cualquier cambio se refleje simultáneamente en la web y en la aplicación. **Licencia gratuita.**

---

 2. React
![React](https://reactjs.org/logo-og.png)
[Visitar sitio oficial](https://reactjs.org/)

React, desarrollado por Facebook, no es un framework en sí, sino una biblioteca que facilita la creación de aplicaciones web intuitivas. Ofrece un marco de trabajo versátil y robusto. Aplicaciones como Facebook e Instagram están hechas con React. **Licencia gratuita.**

---

 3. Vue.js
![Vue.js](https://vuejs.org/images/logo.png)
[Visitar sitio oficial](https://vuejs.org/)

Vue.js se destaca por su interfaz de programación simple, permitiendo el desarrollo de elementos dinámicos sofisticados. Los programadores pueden seleccionar los módulos que les interesan y descartar otros. Nintendo utiliza Vue en varios de sus sitios web oficiales. **Licencia gratuita.**

---

 4. Ember
![Ember](https://emberjs.com/images/logo.png)
[Visitar sitio oficial](https://emberjs.com/)

Ember ha ganado popularidad desde su lanzamiento en 2015 por su versatilidad. Ofrece enlace de datos bidireccional, permitiendo actualizaciones en tiempo real desde diferentes dispositivos. Se utiliza en sitios como LinkedIn y en la aplicación de música de Apple. **Licencia gratuita.**

---

 5. Node.js
![Node.js](https://nodejs.org/static/images/logo.svg)
[Visitar sitio oficial](https://nodejs.org/)

Node.js se ejecuta del lado del servidor y facilita la creación de aplicaciones escalables. Es ideal para aplicaciones con alto tráfico en tiempo real. Netflix, PayPal y Uber han utilizado Node.js en su desarrollo. **Licencia gratuita.**

---

 6. Meteor
![Meteor](https://www.meteor.com/images/og_image.png)
[Visitar sitio oficial](https://www.meteor.com/)

Meteor es un framework orientado a la generación de aplicaciones web en tiempo real y está basado en eventos. Actúa como un intermediario entre la base de datos y la interfaz de usuario, sincronizando ambas partes. Es gratuito y de código abierto, ideal para crear prototipos rápidamente. **Licencia gratuita.**


## Curiosidades  
 Datos Interesantes sobre JavaScript (ECMAScript)

- **Nombre Real:** Aunque comúnmente se le llama "JavaScript", su nombre oficial es **ECMAScript**. "JavaScript" es una marca registrada por Sun Microsystems y se utiliza para referirse a las implementaciones de ECMAScript.

- **Creación:** JavaScript fue creado en **1995** por el programador **Brendan Eich** en tan solo **10 días**. Su diseño se inspiró en varios lenguajes, incluyendo **Java, Perl, Scheme, HyperTalk, Self** y **AWK**.

- **Propósito Original:** El lenguaje fue desarrollado para interactuar de manera ágil con los elementos del **DOM** y realizar animaciones, complementando así las funcionalidades ofrecidas por **Java**.

- **Palabra Reservada:** "undefined" no es una palabra reservada en JavaScript. Por lo tanto, se puede redefinir. En cambio, "null" representa la ausencia total de valor, y en JavaScript, es considerado un objeto.

- **Igualdad Estricta:** La igualdad estricta **"==="** fue introducida en **1999**. Antes de esto, no había una manera directa de diferenciar entre un número y un string que tuvieran el mismo valor.

- **Tipado Estricto:** Se planeaba implementar el tipado estricto en **ECMAScript 4**, que ahora se puede encontrar en **TypeScript**.

- **NaN:** Aunque "NaN" significa "not a number", su tipo (`typeof`) es **'Number'**.

- **Ejecutando en un Solo Hilo:** JavaScript es un lenguaje de programación de **un solo hilo**, lo que significa que los accesos a distintos orígenes se realizan de forma secuencial. No se puede procesar información en paralelo, lo que limita la mejora del rendimiento al acceder a múltiples orígenes.

## Ejemplo de codigos

[Ejemplo de codigos JAVASCRIPT](https://github.com/NuriaRodvin/M05-UF01-2025/blob/6ce94eacdb195cc436e79e89858ce546bfb9dcff/Ejemplo%20de%20codigos%20JAVASCRIPT)


[🏠 Volver a Inicio](Home)


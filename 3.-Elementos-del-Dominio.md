![](https://miro.medium.com/proxy/1*FBE64_B7pgb581hzOAx29Q.png)
# Entidades
Las entidades son objetos que tienen identidad, normalmente un GUID, UUID o ID. Esto significa que aunque dos objetos de la misma clase, tengan los mismo valores de atributos, no son iguales, sino que la identidad* es quien los identifica como el mismo objeto. Las entidades son capaces de ser buscadas, almacenadas y recuperadas. 

Pero… ¿cómo identificamos una entidad? Hay que tener en cuenta que según el contexto, una entidad represente algo particular del mismo. Un ejemplo sencillo podría ser el siguiente:

Una aplicación de turnos necesita modelar dos contextos diferentes: uno el manejo de citas y otro el manejo de clientes.
En el caso del manejo de clientes, va a constar de un simple CRUD.
Pero en el caso del contexto de “los turnos”, se va a hacer referencia a un cliente para persistir un turno.
Pero en este contexto, un cliente no cumple la regla de “track, look it, retrieve and store”. En ese contexto, se convierte en una entidad de datos. ¿Por qué este enfoque? Cuando un usuario da de alta un turno, seguramente solo le interesen algunos de los datos del cliente, pero no le va a interesar modificar ningún atributo del mismo, es decir solo se comporta como un objeto de lectura y no va a existir una persistencia por alcance sobre el mismo (sería raro pensar que al dar de alta un turno, se modifiqué el campo “nombre” del cliente en dicho momento).
Entonces, podríamos tener en un contexto una entidad con mayor importancia, que tenga que respetar la regla de retrieve, edit, track. Y podemos tener otras entidades que son referenciables, las cuales no podemos editar pero necesitamos recuperar. También son entidades, pero un cambio en alguno de sus atributos dentro de otro contexto, no debería ser una acción permitida o necesaria.

Podríamos relacionar el concepto de SRP — Single Responsibility Principle, donde cada entidad cumpla con su responsabilidad dentro contexto en el que se encuentra, y tiene una sola intención para modificarse.

# Objetos de valor
Existen casos en el que un objeto en particular no se comporta como una entidad, no todos los objetos deben ser identificables. En estos casos, las entidades necesitan objetos que tengan un comportamiento bien definido en el que se describe cierto aspecto del dominio. Son llamados Value Objects.

Por ejemplo: en un sistema de turnos, podríamos querer agrupar el rango de fechas y que tenga un comportamiento especial.
Entonces, una entidad Turno, va a tener un rango de fechas que representa el comienzo y el fin del mismo.
Entonces, los Value Objects también respetan el principio de cohesión y encapsulamiento de responsabilidades.

Otras características de los values objects son:
* Inmutabilidad: si queremos nuevos valores, no podemos modificar sus atributos, sino crear uno nuevo
* No tienen identidad, entonces son objetos que pueden ser creados y descartados en cualquier momento.
* A nivel implementación, no se debe poder alterar el estado interno y todos los métodos públicos deben comportarse como creacionales, retornando un nuevo objeto con los datos modificados.
* La igualdad entre objetos va a estar dada por el valor de sus atributos.

# Servicios
Existe lógica o reglas de negocios que no pertenecen particularmente a un objeto del dominio y no tiene sentido que se encuentre en alguno de ellos. Este comportamiento representa una parte importante del dominio, pero no encaja en ningún value object o entidad. Un ejemplo podría ser la operación de “transferencia” entre dos cuentas bancarias: ese comportamiento ¿a que objeto le pertenece? ¿al emisor? ¿o al receptor? En cualquier lugar que lo situemos, pareciera no encajar con respecto al comportamiento que una cuenta bancaria debe tener.
Para estos casos, seguramente necesitemos agrupar esta lógica en objetos particulares, los llamados Servicios de Dominio.

Si agregamos esta lógica dentro de alguna entidad, además de darle comportamiento que no le corresponde, estaríamos aumentando el acoplamiento con otras clases que no corresponden a la entidad en particular.
Entonces, este comportamiento encapsulado en un servicio, no debe mal interpretarse: si toda la lógica de negocio es enviada a un servicio, las entidades y value-objects pueden quedar anémicos y no es lo que estamos buscando. Tampoco hay necesidad que un servicio tenga millones de métodos, porque se pierde la intención del objeto y se convierte en un bad smell (Large Class).

Ocurre que al utilizar estos servicios, estemos programando con interfaces de los mismos y sus implementaciones se encuentre en la capa de infraestructura. Esta diferenciación suele darse así:
* Los servicios que solo representan lógica de negocio e interactúan con objetos del dominio, se deben encontrar en el core domain.
* Los servicios que interactúan con entidades externas, deben estar en la capa de infraestructura, como por ejemplo: EmailSender, SmsSender, ReporterPrinter.

# Módulos
Los módulos son “espacios” separados que sirven para organizar el código: sirve como un contenedor para un conjunto de clases específicas de la aplicación.

Cuando nuestro modelo comienza a crecer y tiene contiene demasiadas clases lo cual hace difícil el seguimiento de las mismas, se debe dividir el modelo en Módulos. Estos módulos deben tener bajo acoplamiento con las clases de otros módulos y una alta cohesión entre las clases dentro módulo.

# Agregados
Una agregación tiene una sola raíz y todas las operaciones deben realizarse a través de ella. Esta raíz es una entidad, puede tener referencias a los objetos agregados, pero ningún objeto del exterior puede tener referencias a los objetos dentro de la agregación, toda operación debe ocurrir por la raíz.

La existencia de la agregación se da en una sola dirección, si la raíz es eliminada, todo los objetos agregados a ella también deberán ser eliminadas, no tienen sentido de existencia si la raíz deja de existir.
La recuperación se debe realizar siempre a través de las raíces, aunque necesitemos un dato que se encuentra dentro de los agregados.

Las agregaciones aseguran la integridad de datos y fuerzan las invariantes. Cualquier cambio que se intenta realizar, debe ocurrir desde la raíz, y desde allí podemos forzar las invariante entre los objetos. Por ejemplo:
* Es un objeto Factura, y una lista de LineaFactura, ¿una agregación? Si, y Factura es root. La existencia de Factura es en una sola dirección, si se elimina la factura deberían eliminarse las Lineas, y podemos asegurar la invariante de que no puedan repetirse productos para distintas lineas.
* Si pensamos en un sistema de turnos, un turno con su rango de tiempo ¿es un root de una agregación? Si queremos verificar que no se solapen, ¿podríamos hacerlo en la entidad Turno? Las invariantes no se pueden asegurar, porque ese objeto no conoce a los demás turnos. Creamos un objeto, llamado Planificador, que contiene una lista de Turno. Allí podemos asegurar que la invariante de no solapamiento, se cumpla. Si se elimina el planificador, se eliminan todos los turnos asociados.
Los objetos agregados y la raíz deben respetar las invariantes SIEMPRE. Entonces, hay que tener cuidado a la hora de diseñar las raíces de nuestras agregaciones.

Y ¿qué sucede con los productos en las lineas? Aquí ocurre algo parecido, seguramente el producto pueda cambiar de precio debido a la inflación (todos los meses desgraciadamente), pero no queremos que nuestra linea de factura, se modifique y aumente o disminuya de valor.
Entonces, eso significa que LineaFactura, no debe tener una referencia a Producto, sino que debe tener un producto como value object. Ocurre lo mismo con la dirección de un cliente: puede cambiar de dirección, pero la factura ya fue emitida para la dirección anterior y eso no va a modificarse! También, podría ocurrir que se modifiqué sin intención la dirección del cliente, y enviemos a persistir la factura… vamos a tener una modificación, que no estábamos esperando (un side-effect!).

# Factory
Puede ocurrir que la construcción de Entidades y Agregaciones sea demasiado compleja. Y en realidad, lo que nos interesa es la utilización y no tanto la fabricación del mismo: es como cuando utilizamos cualquier electrodoméstico, solamente lo usamos y delegamos la fabricación en algún señor que se dedique a eso.
Ocurre lo mismo con las Entidades y Agregaciones, internamente puede ocurrir que sean estructuras complejas, y conocer estructuras internas para su fabricación sería violar el principio de encapsulamiento. Por ende, vamos a delegar la fabricación en un objeto Factory.
Este objeto, tendrá la responsabilidad de fabricar objetos complejos, centralizando el conocimiento de la fabricación (y que no quede desperdigada por todo nuestro código), mejorando la calidad del mismo, generando código testeable.

Hay ciertos casos en los que agregar una fábrica sería aumentar la complejidad, más que reducir y centralizarla.
Si hay objetos simples de crear, no hay objetos anidados o agregados para fabricar, no vamos a necesitar un objeto con dedicación especial y con un simple constructor se puede arreglar.

# Repositorios
Toda la lógica, debería estar encapsulada en los Repositorios.
Cada Aggregate Root debería tener asociado un repositorio, así como las entidades que no se encuentran dentro de agregaciones.
En si, un repositorio es similar a una colección de objetos pero que tiene capacidad de elaborar consultas un poco más avanzada.

Si realizamos una búsqueda podremos ver que es un patrón muy difundido incluso por fuera de DDD. Nos obliga a la separación de conocimientos (separation of concerns), permite código más testeable (por el encapsulamiento), permite desacoplar la persistencia de las entidades que necesitan ser persistidas y delegar la persistencia.

De manera simple, podríamos decir que los repositorios tendrían que tener las operaciones básicas de Create, Retrieve, Update, Delete (querido CRUD).


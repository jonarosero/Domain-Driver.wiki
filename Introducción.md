# ¿Qué es?
![](https://miro.medium.com/max/700/1*S1xSOP1xCnO7GiNH9RURzw.png)

Domain Driven Design (desde ahora DDD) es un enfoque de desarrollo de software utilizado por Eric Evans en su libro “ Domain-Driven Design — Tackling Complexity in the Heart of Software, 2004”.
Representa distintas claves, terminología y patrones utilizados para desarrollar software donde el dominio es lo más central e importante de una determinada organización.
Sus principios se basan en:
Colocar los modelos y reglas de negocio de la organización, en el core de la aplicación
Basar nuestro dominio complejo, en un modelo de software.
Se utiliza para tener una mejor perspectiva a nivel de colaboración entre expertos del dominio y los desarrolladores, para concebir un software con los objetivos bien claros.
Hay distintos aspectos que pueden generar la caída de un proyecto, como la burocracia, objetivos pocos claros, problemas técnicos del equipo, problemas de elicitación de requerimientos; pero en software de un dominio complejo y una esperanza de vida un poco más larga puede ser que su caída sea debido a problemas de diseño.
Normalmente, en sistemas Enterprice que necesitan soporte y mantenimiento posterior a la puesta en producción, un mal diseño acortaría su vida útil por no poder comprender las distintas partes o poder extenderse con facilidad.

# ¿Qué problema resuelve?
Depende del caso o proyecto nos podemos encontrar con que la complejidad de muchas aplicaciones no está en la parte técnica sino en la lógica del negocio o dominio.

El dilema empieza cuando intentamos resolver problemas del dominio con tecnología. Eso provoca que, aunque la aplicación funcione, no haya nadie capaz de entender realmente cómo lo hace.
Es habitual que surja el anti-patrón “Modelo del Dominio Anémico”, en inglés (Anemic Domain Model). Si esto sucede, nos encontraremos con objetos que llevan nombres sacados del dominio y forman una estructura que, a primera vista, parece un modelo del dominio pero la realidad es que estos objetos son solo un conjunto de datos sin comportamiento, implementados por la lógica en objetos servicio.

Al hacer DDD evitamos esta y otras malas prácticas, previniendo así que acabemos con una aplicación complicada al momento de mantenerla.

# ¿Qué significa el Modelo?

El Modelo se refiere al conocimiento que el equipo tiene sobre el dominio. Este incluye solo la parte relevante para los casos de uso que se implementan en la aplicación.

La idea es que el conocimiento se vaya refinando y adaptando constantemente a medida que se aprenda sobre el dominio. El objetivo es ahorrar energía en soluciones técnicas y sobrecargo de los desarrolladores a aprender los principios del negocio.

El Modelo también se define como el lenguaje común usado por los desarrolladores y los expertos del dominio, lo que facilita la comunicación con los expertos y evita malos entendidos.
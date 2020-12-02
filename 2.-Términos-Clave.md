# Dominio
Es el problema específico que estamos intentando resolver del mundo real. Nosotros tenemos que abstraernos de este dominio, generando una abstracción a través de un modelo. Representa todo el conocimiento de un experto; pero este conocimiento es difícil de plasmar en un desarrollo de software. Un dominio “real” tiene demasiada información que plasmar y es tarea en conjunto la decisión de las abstracciones a lograr. El primer y principal requerimiento de un modelo de dominio es ser consistente y sin contradicciones.
## Dominio principal o Core Domain
El diferenciador clave para el negocio del cliente: algo que deben hacer bien y no pueden subcontratar.
## Subdominio
separan las características o aplicaciones que su software debe admitir o debe interactuar. Es la segregación de un dominio más general en uno más acotado, cohesivo y comprensible.
# Lenguaje ubicuo
La comunicación efectiva entre los desarrolladores y los expertos del dominio es esencial para el proyecto. Un lenguaje común, que sea representado en el dominio, tanto como en los bounded contexts ( luego vemos que significa esto) es muy importante, para evitar tener problemas futuros y desarrollar un software exitoso, donde la comunicación sea el pilar para su obtención.

Una incompatibilidad en el lenguaje puede generar traducciones que no son necesarias, e incluso el problema de la traducción ida-vuelta: se traduce algo desde un idioma a otro, y luego cuando se intenta traducir en reversa, tiene otro significado.

Hay que tener en cuenta que los desarrolladores, están acostumbrados a lidiar con términos relacionados a objetos, base de datos, uml, etc; y los expertos de dominio no entienden para nada este lenguaje. Es importante definir y tener muy en cuenta estos posibles “fallos” del lenguaje, ambigüedades que pueden generar errores futuros en el desarrollo de un modelo del dominio. En el ejemplo anterior, es difícil definir la brecha entre que es un cliente (un animal o una persona); a su vez esos mismos conceptos utilizados están mal expresados: no es un animal, es una mascota; no es una persona, es un dueño.

Entonces, podríamos decir que el modelo es donde debe recaer el lenguaje utilizado, no puede haber discrepancia en lo que se habla y lo que se desarrolla. Tiene que ser un recurso donde todos podamos “hablar” el mismo idioma, podríamos comparar el dominio como un diccionario del Ubiquitous Language.

La única manera que tenemos de testear y mejorar nuestro lenguaje del dominio es forzarlo en las conversaciones que tenemos con un determinado experto del dominio, para que afloren dudas y certezas, para asegurarnos que el lenguaje utilizado es el correcto.
# Ventajas
* Comunicación efectiva entre expertos del dominio y expertos técnicos a través de _Ubiquitous Languge_.
* Foco en el desarrollo de un área dividida del dominio (subdominio) a través de _Bounded Context’s_.
* El software es más cercano al dominio, y por lo tanto es más cercano al cliente.
* Código bien organizado, permitiendo el testing de las distintas partes del dominio de manera aisladas.
* Lógica de negocio reside en un solo lugar, y dividida por contextos.
* Mantenibilidad a largo plazo.
# Desventajas
* Aislar la lógica de negocio con un experto de dominio y el equipo de desarrollo suele llevar mucho esfuerzo a nivel tiempo.
* Necesitamos un experto de dominio —¿ DDD sin Domain-Experts?
* Una curva de aprendizaje alta, con patrones, procedimientos,…
* Este enfoque solo es sugerido para aplicaciones donde el dominio sea complejo, no es recomendado para simples CRUD’s.

Aunque seguramente aplicar DDD en un estado puro puede llegar a ser complejo, seguramente se pueden adaptar estos conceptos para utilizar los necesarios o los mas interesantes a la hora de decidir nuestra arquitectura. Hay varios enfoques de aplicación de estos conceptos: Onion Architecture, Hexagonal Architecture, Clean Architecture, entre otras.
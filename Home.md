# Diseño dirigido por dominio
### Se debe recordar que DDD no define implementaciones, define conceptos y ‘reglas de implementación’. Por tanto es independiente de cualquier framework y lenguaje, pero si tiene un enfoque orientado a los microservicios.
### El diseño guiado por el dominio, en inglés: domain-driven design (DDD), es un orientación para el desarrollo de software con necesidades complejas mediante una profunda unión entre la implementación y los conceptos del modelo y núcleo del negocio. El DDD no es una tecnología ni una metodología, este provee una estructura de prácticas y terminologías para tomar decisiones de diseño que enfoquen y aceleren el manejo de dominios complejos en los proyectos de software. El término fue acuñado por Eric Evans en su libro "Domain-Driven Design - Tackling Complexity in the Heart of Software".
​## Ventajas de usar domain-driven design: 
· Comunicación efectiva entre expertos del dominio y expertos técnicos a través de Ubiquitous Language. 
· Foco en el desarrollo de un área dividida del dominio (subdominio) a través de Bounded Context’s. 
· El software es más cercano al dominio, y por lo tanto es más cercano al cliente. 
· Código bien organizado, permitiendo el testing.
### Para llevar a cabo la tarea de vincular el conocimiento del dominio a la implementación del modelo disponemos de diferentes elementos. Describiremos los elementos que son utilizados para modelar operaciones que pertenecen a un objeto concreto (entidades y value objects), y los elementos que representan actividades o acciones que pertenecen conceptualmente a más de un objeto.
## Entities
### Las entidades son objetos del modelo que se caracterizan por tener identidad en el sistema, los atributos que contienen no son su principal característica. Representan conceptos con una identidad que se mantienen en el tiempo, y que con frecuencia también se mantienen bajo distintas representaciones de la entidad.
## Value objects
### Al contrario que las entidades los value objects representan conceptos que no tienen identidad. Simplemente describen características. Por lo tanto solo nos interesan sus atributos.



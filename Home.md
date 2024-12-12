## Manifiesto Reactivo
Los sistemas construidos como Sistemas Reactivos son más flexibles, con bajo acoplamiento y [escalables](https://www.reactivemanifesto.org/glossary#Scalability). Esto hace que sean más fáciles de desarrollar y abiertos al cambio. Son significativamente más tolerantes a [fallos](https://www.reactivemanifesto.org/glossary#Failure) y cuando fallan responden con elegancia y no con un desastre. Los Sistemas Reactivos son altamente responsivos, dando a los [usuarios](https://www.reactivemanifesto.org/glossary#User) un feedback efectivo e interactivo.
Los Sistemas Reactivos son:

**Responsivos:** El [sistema](https://www.reactivemanifesto.org/glossary#System) responde a tiempo en la medida de lo posible. La responsividad es la piedra angular de la usabilidad y la utilidad, pero más que esto, responsividad significa que los problemas pueden ser detectados rápidamente y tratados efectivamente.

**Resilientes:** El sistema permanece responsivo frente a [fallos](https://www.reactivemanifesto.org/glossary#Failure). Esto es aplicable no sólo a sistemas de alta disponibilidad o de misión crítica - cualquier sistema que no sea resiliente dejará de ser responsivo después de un fallo.Elásticos: El sistema se mantiene responsivo bajo variaciones en la carga de trabajo. Los Sistemas Reactivos pueden reaccionar a cambios en la frecuencia de peticiones incrementando o reduciendo los [recursos](https://www.reactivemanifesto.org/glossary#Resource) asignados para servir dichas peticiones.Orientados a Mensajes: Los Sistemas Reactivos confían en el [intercambio de mensajes](https://www.reactivemanifesto.org/glossary#Message-Driven) [asíncrono](https://www.reactivemanifesto.org/glossary#Asynchronous) para establecer fronteras entre componentes, lo que asegura bajo acoplamiento, aislamiento y [transparencia de ubicación](https://www.reactivemanifesto.org/glossary#Location-Transparency).

## Patron Observer
El patrón de diseño Observer permite observar los cambios producidos por un objeto, de esta forma, cada cambio que afecte el estado del objeto observado lanzará una notificación a los observadores; a esto se le conoce como Publicador-Suscriptor.
Los observadores son objetos que desean ser notificados cuando cambia el estado del sujeto observable. Cada observador implementa una interfaz o clase abstracta que define un método de actualización. Este método se llama automáticamente cuando el sujeto observable notifica un cambio.
## Ventajas/Desventajas

Las ventajas de la programación reactiva son:

**Mejora la escalabilidad:** La programación reactiva aprovecha los recursos de forma eficiente y puede escalar fácilmente para manejar un gran número de solicitudes.

**Alta disponibilidad:** La programación reactiva se diseña para asegurar que los sistemas estén disponibles durante los períodos de alta demanda.

**Mejora la eficiencia:** La programación reactiva se diseña de tal manera que no se desperdicien recursos. Esto mejora la eficiencia y reduce los costos de computación.
    Simplifica la programación de aplicaciones concurrentes: La programación reactiva simplifica la creación de aplicaciones concurrentes, lo que permite a los desarrolladores centrarse en la lógica de negocios en lugar de administrar los hilos.

**Mejora el rendimiento:** La programación reactiva se diseña para minimizar el tiempo de respuesta y mejorar el rendimiento de la aplicación. Esto permite que la aplicación responda rápidamente a las solicitudes del usuario.

### Desventajas
**Mayor complejidad:** La programación reactiva puede ser más complicada que otras formas de programación. Esto significa que los desarrolladores deben tener una comprensión más profunda de la programación para poder utilizarla de forma eficaz. Esto también significa que los errores pueden ser más difíciles de diagnosticar y corregir.

**Mayor curva de aprendizaje:** Debido a la mayor complejidad de la programación reactiva, también hay una mayor curva de aprendizaje para los desarrolladores. Esto significa que los desarrolladores pueden necesitar pasar más tiempo aprendiendo y practicando los conceptos básicos antes de poder comenzar a escribir código.

**Falta de soporte:** Debido a que la programación reactiva es relativamente nueva, todavía hay una falta de soporte en comparación con otras formas de programación más establecidas. Esto significa que los desarrolladores pueden tener dificultades para encontrar una amplia gama de documentación y recursos útiles si necesitan ayuda para construir aplicaciones con programación reactiva.
## Frameworks Reactivos
Un framework define la estructura de tu futuro proyecto y proporciona las herramientas necesarias que puedes usar como bloques de construcción. Puede incluir: Bibliotecas y módulos para tareas específicas. Se encargan de funciones como manipulación de datos, gestión de sesiones, seguridad, autenticación, etc.
## FrameWorks
React : Un framework de JavaScript que propaga cambios y recalcula sin que el código lo indique explícitamente 

Angular : Un framework de JavaScript que propaga cambios y recalcula sin que el código lo indique explícitamente 

Vue : Un framework de JavaScript que propaga cambios y recalcula sin que el código lo indique explícitamente 

Vert.x : Un framework de aplicación para la creación de aplicaciones web y sistemas reactivos 

Project Reactor : Un framework Java que implementa los Streams Reactivos como modelo de programación 

Akka : Un framework Java que implementa los Streams Reactivos como modelo de programación 

RxJava2 : Un framework Java que implementa los Streams Reactivos como modelo de programación 

Los frameworks reactivos son herramientas que permiten escribir código que reacciona a los cambios en los datos, eventos o entradas de usuario. La programación reactiva se enfoca en trabajar con flujos de datos de manera asíncrona. 
Un framework define la estructura de un proyecto y proporciona las herramientas necesarias para construirlo.
## Operadores



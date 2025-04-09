¿Qué es un Diagrama de Flujo de Datos (DFD)?

Un DFD es una representación gráfica del flujo de datos a través de un sistema de información. Muestra cómo los datos se mueven, se transforman y se almacenan dentro del sistema. Es una herramienta muy útil para comprender y comunicar la lógica de un sistema.

Elementos principales de un DFD:

Entidad Externa (Cuadrado o Rectángulo): Representa una fuente o destino de datos que está fuera del sistema que se está modelando (por ejemplo, un cliente, un proveedor, otro sistema).
Proceso (Círculo o Rectángulo con esquinas redondeadas): Representa una actividad o función que transforma los datos.
Flujo de Datos (Flecha): Indica la dirección en la que los datos se mueven entre los elementos del diagrama. La etiqueta de la flecha describe los datos que fluyen.
Almacén de Datos (Dos líneas paralelas abiertas por un lado): Representa un lugar donde se almacenan los datos (por ejemplo, una base de datos, un archivo).
Ejemplo Sencillo: Sistema de Pedidos de una Cafetería

Vamos a modelar un sistema muy básico para tomar pedidos en una cafetería.

1. Identificar las Entidades Externas:

Cliente: Quien realiza el pedido.
Cocinero: Quien prepara el pedido.
2. Identificar los Procesos Principales:

Recibir Pedido: El proceso donde se toma la orden del cliente.
Preparar Pedido: El proceso donde se elabora la bebida o comida.
Entregar Pedido: El proceso donde se entrega el pedido al cliente.
3. Identificar los Flujos de Datos:

Pedido: La información que el cliente proporciona (qué desea ordenar).
Detalles del Pedido: La información del pedido que se envía al cocinero.
Pedido Preparado: El producto terminado que el cocinero entrega.
Pedido Entregado: La confirmación de que el pedido ha sido entregado al cliente.
4. Identificar los Almacenes de Datos (si los hay en este ejemplo simple):

En este ejemplo muy simple, podríamos considerar un almacén de datos para guardar el menú, pero para mantenerlo sencillo, omitiremos un almacén explícito por ahora. En un sistema más complejo, tendríamos una base de datos de productos, precios, etc.

5. Dibujar el Diagrama de Nivel 0 (Diagrama de Contexto):

Este diagrama muestra el sistema como una única burbuja y sus interacciones con las entidades externas.

+-------------+      Pedido      +-----------+      Pedido Entregado    +----------+
|   Cliente   |----------------->| Sistema de|------------------------->| Cliente  |
+-------------+                  |  Pedidos  |                          +----------+
                                 +-----------+
                                       ^
                                       | Detalles del Pedido
                                       |
+-----------+      Pedido Preparado    |
| Cocinero  |<-------------------------+
+-----------+

6. Dibujar el Diagrama de Nivel 1 (Descomposición del Sistema):

Este diagrama descompone el proceso principal del sistema en subprocesos.

+-------------+      Pedido      +---------------+
|   Cliente   |----------------->| Recibir Pedido|
+-------------+                  +---------------+
                                        | Detalles del Pedido
                                        v
                                +-----------------+      Pedido Preparado    +-----------+
                                | Preparar Pedido |<-------------------------| Cocinero  |
                                +-----------------+                          +-----------+  
                                        | Pedido Preparado
                                        v
                                +-----------------+      Pedido Entregado    +----------+
                                | Entregar Pedido |------------------------->| Cliente  |
                                +-----------------+                          +----------+  
Explicación del Diagrama de Nivel 1:

El Cliente envía un Pedido al proceso "Recibir Pedido".
El proceso "Recibir Pedido" toma el pedido y genera los Detalles del Pedido, que se envían al proceso "Preparar Pedido".
El proceso "Preparar Pedido" recibe los detalles y, una vez preparado, envía el Pedido Preparado al proceso "Entregar Pedido" y también al Cocinero (indicando que el pedido está listo).
El proceso "Entregar Pedido" recibe el Pedido Preparado y lo entrega al Cliente, enviando una confirmación de Pedido Entregado (aunque en este diagrama la flecha va directamente al Cliente para simplificar).
Herramientas para crear DFDs:

Existen muchas herramientas que te facilitan la creación de DFDs, tanto online como de escritorio:

Diagrams.net (antes draw.io): Gratuita y muy popular.
Lucidchart: De pago, pero con una versión de prueba.
Microsoft Visio: De pago, parte de la suite Microsoft Office.
Edraw Max: De pago, con una versión gratuita limitada.
Consejos para crear DFDs:

Empieza por el nivel más alto (Diagrama de Contexto): Define los límites del sistema y sus interacciones externas.
Descompón los procesos gradualmente: Ve de lo general a lo específico en los siguientes niveles.
Utiliza nombres claros y concisos: Tanto para los procesos como para los flujos de datos.
Sé consistente con la simbología: Utiliza siempre los mismos símbolos para los mismos elementos.
Enfócate en el flujo de datos, no en el flujo de control: Los DFDs muestran qué datos se mueven y dónde se transforman, no cuándo o cómo se ejecutan las tareas.
Itera y refina tu diagrama: Es normal tener que ajustar el diagrama a medida que comprendes mejor el sistema.
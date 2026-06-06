# Concern 1: Seguridad y control de acceso

Uno de los concerns más relevantes del cliente es la seguridad, en particular el control de acceso a las funcionalidades que trabajan con información financiera del usuario. En un sistema de créditos, permitir que un usuario no autenticado acceda a simulaciones o recomendaciones representa un riesgo directo sobre la confidencialidad de la información y sobre la integridad del proceso de solicitud.

## Impacto en atributos de calidad

- **Seguridad:** el sistema debe impedir el acceso no autorizado.
- **Confidencialidad:** la información financiera del cliente no debe exponerse a usuarios no autenticados.
- **Integridad:** las simulaciones y recomendaciones deben ser generadas sólo bajo condiciones válidas de acceso.
- **Trazabilidad:** debe ser posible identificar qué usuario solicitó cada operación.

## Cómo impacta en decisiones de arquitectura

Para abordar este concern, la arquitectura debe incorporar autenticación y autorización como parte del flujo de acceso a los endpoints sensibles. En una solución basada en microservicios, esto implica que:

- el usuario debe autenticarse antes de consumir funcionalidades protegidas,
- el token JWT debe validarse antes de procesar solicitudes,
- el servicio receptor o el gateway debe rechazar peticiones sin credenciales válidas,
- la identidad del usuario debe propagarse de forma segura entre servicios.

Esto influye directamente en la forma en que se exponen los endpoints, en la definición de responsabilidades entre microservicios y en la seguridad del gateway.

## Evaluación del diseño actual

La solución actual contempla autenticación basada en JWT en distintas partes del sistema, por lo que existe una intención clara de proteger el acceso. Sin embargo, las pruebas unitarias del Hito 3 evidenciaron que el endpoint `POST /api/recommendation` responde exitosamente incluso cuando no se envía un token de autenticación. Esto indica que la arquitectura sí contempla seguridad, pero no la aplica de forma consistente en todos los endpoints relevantes. En consecuencia, existe una brecha entre el diseño esperado y el comportamiento real del sistema.

## Cambios necesarios para abordar el concern

- exigir autenticación obligatoria en el endpoint de recomendación,
- rechazar solicitudes sin token con respuesta `401 Unauthorized`,
- centralizar la validación de autenticación en el gateway o en middleware compartido,
- asegurar que todas las funcionalidades que usan datos del cliente mantengan el mismo criterio de acceso,
- alinear la documentación funcional con la implementación real.

## Trade-offs

La principal decisión de arquitectura aquí es el equilibrio entre seguridad y simplicidad de acceso. Exigir autenticación antes de acceder a recomendaciones mejora la protección de datos, pero introduce un paso adicional para el usuario y una dependencia más fuerte del sistema de autenticación.

También existe un trade-off entre:

- **desacoplamiento**, si cada servicio valida por separado,
- **consistencia**, si la validación se centraliza en un punto común.

Centralizar la autenticación mejora uniformidad, pero aumenta la dependencia del gateway o del servicio de auth.

## Riesgos asociados

Los principales riesgos detectados son:

- acceso no autorizado a funcionalidades financieras,
- exposición de información sensible,
- inconsistencia entre historias de usuario, pruebas e implementación,
- dificultad para mantener criterios uniformes de seguridad entre microservicios.


# Concern 2: Consistencia de datos y acoplamiento en flujos distribuidos

Otro de los concerns más relevantes del cliente es la consistencia de la información a lo largo del ciclo de vida del crédito. Al transicionar desde una simulación hacia una solicitud formal, y posteriormente a los procesos de evaluación y desembolso, el sistema debe garantizar que los estados del negocio se mantengan sincronizados. En una arquitectura de microservicios donde cada componente gestiona su propia base de datos relacional independiente, asegurar la integridad transaccional sin generar un acoplamiento temporal excesivo representa un desafío arquitectónico mayor.

## Impacto en atributos de calidad

* **Consistencia:** los datos compartidos o derivados deben ser coherentes en todos los microservicios involucrados.
* **Disponibilidad:** el fallo o la latencia de un microservicio secundario no debe bloquear la experiencia del usuario en módulos independientes.
* **Mantenibilidad / Desacoplamiento:** el diseño debe permitir que los servicios evolucionen de forma independiente, minimizando las dependencias directas en cascada.
* **Fiabilidad:** el sistema debe ser tolerante a fallos de red o caídas temporales de servicios durante flujos críticos de negocio.

## Cómo impacta en decisiones de arquitectura

Para abordar este concern, la arquitectura debe definir claramente cómo se propagan los cambios de estado entre los microservicios. En una solución basada en microservicios, esto implica que:

* Se debe evaluar la elección del patrón de comunicación, ponderando llamadas síncronas que garantizan consistencia inmediata frente a comunicación asíncrona para priorizar la disponibilidad.
* Se deben implementar mecanismos de gestión de transacciones distribuidas o patrones de compensación si un flujo complejo falla a mitad de camino.
* Se requiere la configuración de políticas de tolerancia a fallos (timeouts, reintentos o aislamiento) en las llamadas inter-servicio para evitar fallos en cascada.
* Los estados de las entidades compartidas deben modelarse de manera que reflejen fielmente el progreso del flujo distribuido.

Esto influye directamente en la interdependencia operativa de los servicios, en el diseño de los endpoints de comunicación inter-servicio y en la resiliencia general del sistema ante indisponibilidad de componentes.

## Evaluación del diseño actual

La solución actual contempla una división clara de responsabilidades a nivel de bases de datos independientes para cada microservicio, lo cual es correcto desde la perspectiva de aislamiento. Sin embargo, las pruebas de infraestructura y los logs de la plataforma evidenciaron fallos críticos de inicialización y problemas de conectividad inter-servicio debido a dependencias de red no resueltas entre contenedores, lo que provoca la caída inmediata de servicios descendentes. Esto indica que la arquitectura contempla un desacoplamiento lógico en el almacenamiento, pero mantiene un acoplamiento temporal crítico en su ejecución operativa. En consecuencia, la indisponibilidad de un solo nodo interrumpe el flujo completo, generando un riesgo directo de inconsistencia en el estado global del negocio.

## Cambios necesarios para abordar el concern

* Implementar políticas de tolerancia a fallos y reintentos estructurados en las llamadas entre microservicios.
* Diseñar estados de transición intermedios en el ciclo de vida de la entidad para evitar inconsistencias ante respuestas incompletas.
* Resolver de forma definitiva las inconsistencias de red y resolución de nombres en la configuración de orquestación de contenedores.
* Asegurar que los flujos críticos de escritura no dependan de la disponibilidad síncrona absoluta de todos los microservicios secundarios.
* Alinear la tolerancia a fallos de la infraestructura con las expectativas de continuidad del negocio.

## Trade-offs

La principal decisión de arquitectura aquí es el equilibrio entre consistencia y disponibilidad (teorema CAP). Garantizar consistencia inmediata en todo momento requiere bloqueos síncronos y validaciones en tiempo real, lo que reduce la disponibilidad y aumenta el riesgo de fallos en cascada ante la caída de un servicio.

También existe un trade-off entre:
* **Simplicidad de diseño:** si se mantiene una comunicación síncrona lineal directa.
* **Resiliencia del sistema:** si se introduce una arquitectura orientada a eventos o asíncrona.

Implementar mecanismos asíncronos mejora la resiliencia y el desacoplamiento temporal, pero aumenta significativamente la complejidad del desarrollo y la dificultad para auditar los estados del sistema.

## Riesgos asociados

Los principales riesgos detectados son:
* Inconsistencia de estados financieros entre las distintas bases de datos del sistema.
* Degradación total de la plataforma (efecto dominó) ante la indisponibilidad de un único microservicio.
* Pérdida o duplicación de transacciones debido a fallos de red no gestionados durante llamadas operacionales.
* Dificultad para diagnosticar y trazar el origen de un fallo transaccional a lo largo de la arquitectura distribuida.

# Concern 3: Agilidad y disponibilidad del sistema

Finalmente, el último concern relevante del cliente es la disponibilidad *24/7* junto con la agilidad del proceso. Es importante que cuando un usuario quiera cotizar un préstamo, sin importar la hora, pueda cotizarlo y eventualmente, iniciar el proceso de evaluación financiera.

## Impacto en atributos de calidad

- **Disponibilidad:** el sistema debe estar operativo de forma continua para permitir simulaciones, solicitudes, pagos, desembolsos y consultas *24/7*.
- **Rendimiento:** las operaciones críticas (simulación, recomendación personalizada y carga de documentos) deben responder rápido para no empeorar la experiencia de usuario.
- **Escalabilidad:** la plataforma debe soportar *peaks* de carga, especialmente durante campañas masivas o periodos de alta demanda.
- **Usabilidad:** proceso simple y rápido. No genera fricción al usuario.

## Cómo impacta en decisiones de arquitectura

Para abordar este concern, la arquitectura debe diseñarse considerando alta disponibilidad y respuesta rápida en los flujos principales del negocio. En una solución basada en microservicios, esto implica que:

- Se debe evitar que los servicios críticos detengan todo el flujo.
- Debe ser tolerante a fallos.
- Las operaciones que no necesitan respuesta inmediata se permita hacerse de forma asíncrona.
- Incorporación de timeouts.
- Monitoreo y logs para detectar de forma temprana caídas o lentitud.

Esto influye directamente en la elección de patrones de comunicación entre microservicios, en la orquestación de contenedores, en el uso de colas o eventos, en la estrategia de despliegue y en la definición de SLAs internos por servicio.

## Evaluación del diseño actual

La solución actual busca responder al objetivo del cliente de digitalizar el proceso de préstamos de consumo y permitir autoatención mediante canales digitales. Sin embargo, la disponibilidad 24/7 no depende sólo de que el frontend esté disponible, sino de que todo el flujo crítico pueda operar de manera confiable: simulación, recomendación, solicitud, validación de antecedentes, evaluación de riesgo, firma, activación, desembolso y pago de cuotas.

A partir de los concerns anteriores, se observa que existen riesgos de acoplamiento temporal y problemas de conectividad entre servicios. Esto afecta directamente este concern, porque si un microservicio requerido por el flujo no está disponible, el usuario podría quedar bloqueado en medio del proceso. Por ejemplo, si el servicio de recomendación, evaluación de riesgo o carga documental falla, la experiencia deja de ser ágil y el sistema pierde continuidad operacional.

## Cambios necesarios para abordar el concern

- Monitoreo continuo a servicios críticos y alertas ante caídas.
- Mecanismos de resiliencia.
- Definir operaciones asíncronas y síncronas.
- Permitir que los servicios críticos escalen junto a la demanda.
- Permitir al usuario avanzar parcialmente si algún servicio no se encuentra disponible.

## Trade-offs

La principal decisión de arquitectura aquí es el equilibrio entre agilidad, disponibilidad y consistencia. Si todo el proceso se ejecuta de forma síncrona y secuencial, es más simple asegurar consistencia inmediata, pero el sistema se vuelve más lento y más vulnerable a fallos en cascada.

También existe un trade-off entre:

- **Respuesta inmediata**: entregar al usuario una simulación o recomendación rápida, aunque algunos datos aún estén pendientes de validación.
- **Precisión del resultado**: esperar todas las validaciones externas antes de entregar una respuesta definitiva.

## Riesgos asociados

Los principales riesgos detectados son:

- Caída del sistema en horarios no hábiles, afectando el objetivo de operación 24/7.
- Lentitud en simulaciones o recomendaciones, provocando abandono del proceso por parte del cliente.
- Fallos en servicios externos que bloqueen solicitudes, firmas, pagos o desembolsos.
- Caídas en cascada por dependencias síncronas entre microservicios.
- Incapacidad de soportar campañas masivas o aumentos bruscos de demanda.

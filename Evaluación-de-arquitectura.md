# Evaluación de arquitectura – Concern 1: Seguridad y control de acceso

## Concern identificado

Uno de los concerns más relevantes del cliente es la **seguridad**, en particular el **control de acceso** a las funcionalidades que trabajan con información financiera del usuario. En un sistema de créditos, permitir que un usuario no autenticado acceda a simulaciones o recomendaciones representa un riesgo directo sobre la confidencialidad de la información y sobre la integridad del proceso de solicitud.

## Impacto en atributos de calidad

Este concern impacta principalmente en los siguientes atributos de calidad:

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

La solución actual contempla autenticación basada en JWT en distintas partes del sistema, por lo que a nivel arquitectónico existe una intención clara de proteger el acceso. Sin embargo, las pruebas unitarias del Hito 3 evidenciaron que el endpoint `POST /api/recommendation` responde exitosamente incluso cuando no se envía un token de autenticación.

Esto indica que la arquitectura **sí contempla seguridad**, pero **no la aplica de forma consistente en todos los endpoints relevantes**. En consecuencia, existe una brecha entre el diseño esperado y el comportamiento real del sistema.

## Cambios necesarios para abordar el concern

Para resolver este problema, sería necesario:

- exigir autenticación obligatoria en el endpoint de recomendación,
- rechazar solicitudes sin token con respuesta `401 Unauthorized`,
- centralizar la validación de autenticación en el gateway o en middleware compartido,
- asegurar que todas las funcionalidades que usan datos del cliente mantengan el mismo criterio de acceso,
- alinear la documentación funcional con la implementación real.

## Trade-offs

La principal decisión de arquitectura aquí es el equilibrio entre **seguridad** y **simplicidad de acceso**. Exigir autenticación antes de acceder a recomendaciones mejora la protección de datos, pero introduce un paso adicional para el usuario y una dependencia más fuerte del sistema de autenticación.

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

## Conclusión del concern

La arquitectura actual reconoce la necesidad de autenticación, pero el comportamiento observado en pruebas demuestra que el control de acceso no está completamente aplicado. Por lo tanto, este concern justifica una modificación en la historia de usuario y en la implementación del endpoint para asegurar que sólo usuarios autenticados puedan solicitar recomendaciones personalizadas.
# Iteración de HUs basada en pruebas y trazabilidad

## Contexto

En esta parte revisamos las HUs que ya veníamos trabajando, tomando en cuenta lo que pasó con las pruebas del Hito 3 y lo que se vio en la revisión de arquitectura.

Las HUs revisadas fueron:

- HU1: Estimación de probabilidad de aprobación personalizada.
- HU5: Simulación recomendada.

Las dos están relacionadas con el endpoint `POST /api/recommendation`.

---

## Evidencia considerada

En las pruebas del Hito 3 se vio que la recomendación funciona bien cuando se usan datos válidos. El sistema respondió con los valores esperados de monto, cuota y plazo.

El problema apareció en la prueba `test_recommendation_without_token`. En ese caso se esperaba que el sistema rechazara la solicitud con `401 Unauthorized`, pero respondió `200 OK` y generó igual la recomendación.

Por esto, el problema no está tanto en el cálculo de la recomendación, sino en que el endpoint permite usar la funcionalidad sin estar autenticado.

---

##  Matriz de trazabilidad

| HU original | Prueba / hallazgo | Resultado | Problema detectado | Decisión | Cambio realizado |
|---|---|---|---|---|---|
| HU1 | `test_recommendation_success` | Aprobado | La recomendación funciona correctamente | Mantener funcionalidad | Se mantiene el cálculo de recomendación |
| HU1 | `test_recommendation_without_token` | Fallido | Se puede pedir recomendación sin token | Modificar HU | Se agrega autenticación obligatoria |
| HU5 | Prueba con ingreso normal | Aprobado | El cálculo funciona bien | Mantener funcionalidad | Se mantiene la lógica |
| HU5 | Prueba con ingreso menor | Aprobado | La recomendación se ajusta según ingreso | Mantener funcionalidad | Se mantiene el cálculo |
| HU1 / HU5 | Revisión de arquitectura | Hallazgo | JWT existe, pero no se aplica bien en este endpoint | Modificar HU | Se actualizan criterios y tareas |

---

##  Iteración de HU1

### HU1 original

Como usuario registrado de la aplicación quiero simulaciones personalizadas para maximizar las probabilidades de aprobación del crédito.

### Decisión

Modificar.

### Justificación

La HU1 sigue siendo importante, porque la simulación personalizada es una de las funciones principales del sistema. Además, las pruebas mostraron que el cálculo de la recomendación funciona correctamente.

El problema es que una prueba mostró que se podía generar una recomendación sin token. Eso no debería pasar, porque esta funcionalidad trabaja con información financiera del usuario.

Por eso no se elimina la HU ni se cambia completa, pero sí se ajusta para dejar claro que el usuario debe estar autenticado.

### HU1 v2

Como usuario registrado y autenticado, quiero recibir una simulación personalizada de crédito, para conocer mis probabilidades de aprobación de forma segura.

### Criterios de aceptación actualizados

- Si el usuario está autenticado, el sistema debe mostrar monto, cuota, plazo y probabilidad de aprobación.
- Si el usuario no envía un token válido, el sistema debe rechazar la solicitud con `401 Unauthorized`.
- Antes de generar la recomendación, el endpoint debe validar la autenticación del usuario.

### Cambios realizados

| Elemento | Cambio |
|---|---|
| Redacción | Se agrega que el usuario debe estar autenticado |
| Criterios de aceptación | Se agrega el caso sin token |
| Pruebas | Se mantiene la prueba exitosa y se valida la prueba sin token |
| Arquitectura | Se debe aplicar JWT en `POST /api/recommendation` |
| Documentación | Se registra como HU1 v2 |

### Rationale

Se hizo este cambio porque la prueba sin token dejó en evidencia una falla de seguridad. La recomendación de crédito no debería generarse si el usuario no está autenticado.

---

##  Iteración de HU5

### HU5 original

Como cliente que busca tomar un préstamo quiero una simulación recomendada para saber qué monto es más probable que me aprueben.

### Decisión

Modificar.

### Justificación

La HU5 se mantiene porque las pruebas mostraron que el sistema recomienda correctamente según el ingreso del usuario. Es decir, la lógica de cálculo está funcionando.

El detalle es que esta HU usa el mismo endpoint que HU1, por lo que también queda afectada por el problema de autenticación.

Por eso se actualiza la HU para indicar que el cliente debe estar autenticado antes de pedir una recomendación.

### HU5 v2

Como cliente autenticado que busca tomar un préstamo, quiero recibir una simulación recomendada según mi ingreso, para saber qué monto tiene más probabilidad de ser aprobado.

### Criterios de aceptación actualizados

- Si el cliente está autenticado e ingresa sus datos, el sistema debe mostrar una recomendación.
- Si el ingreso del cliente es menor, el sistema debe ajustar monto y cuota según su capacidad de pago.
- La recomendación debe mostrar monto, cuota y plazo.
- Si el cliente no envía token válido, el sistema debe responder con `401 Unauthorized`.

### Cambios realizados

| Elemento | Cambio |
|---|---|
| Redacción | Se agrega que el cliente debe estar autenticado |
| Criterios de aceptación | Se agrega validación de token |
| Pruebas | Se mantienen las pruebas de cálculo |
| Arquitectura | Se alinea con el control de acceso del sistema |
| Documentación | Se registra como HU5 v2 |

### Rationale

La HU5 se cambia porque, aunque el cálculo funciona bien, igual existe el riesgo de que alguien use el endpoint sin autenticarse. Como se usan datos financieros, la recomendación debe estar protegida.

---

##  Tareas derivadas

| Tarea | Tipo | HU relacionada | Motivo |
|---|---|---|---|
| Agregar middleware JWT al endpoint `POST /api/recommendation` | Código | HU1 / HU5 | Evitar uso sin autenticación |
| Retornar `401 Unauthorized` si no hay token válido | Código | HU1 / HU5 | Corregir la prueba fallida |
| Mantener pruebas con token válido | Pruebas | HU1 / HU5 | Verificar que la recomendación siga funcionando |
| Ajustar prueba `test_recommendation_without_token` | Pruebas | HU1 | Confirmar que ahora se rechaza sin token |
| Actualizar criterios de aceptación | Documentación | HU1 / HU5 | Dejar la HU alineada con las pruebas |
| Registrar HU1 v2 y HU5 v2 | Documentación | HU1 / HU5 | Mantener trazabilidad con la versión anterior |

---

## Cierre

Con esta revisión se mantiene lo que ya funcionaba de HU1 y HU5, especialmente el cálculo de recomendaciones.

El principal cambio es agregar la autenticación como requisito obligatorio, porque las pruebas mostraron que el endpoint podía responder aunque no se enviara token.

Así queda más clara la trazabilidad entre pruebas, error encontrado, decisión tomada y nueva versión de las HUs.
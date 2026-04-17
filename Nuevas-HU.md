### HU 1
**Descripción**: Como usuario registrado de la aplicación quiero simulaciones personalizadas para maximizar las probabilidades de aprobación del crédito.

Criterios de aceptación:
- Dado que el usuario está registrado y ha ingresado sus datos financieros, cuando solicita una simulación, entonces el sistema muestra una simulación personalizada de crédito.
- Dado que el sistema genera una simulación personalizada, cuando el usuario revisa el resultado, entonces puede ver una estimación de sus probabilidades de aprobación.

Post-it relacionados:
- P-26
- P-29

### HU 2
**Descripción**: Como usuario que va a solicitar un préstamo quiero subir todos los documentos de forma digital para agilizar la solicitud.

Criterios de aceptación:
- Dado que el usuario está en el proceso de solicitud, cuando selecciona sus documentos y los carga en la plataforma, entonces el sistema adjunta los archivos correctamente a la solicitud.
- Dado que los documentos fueron subidos, cuando la carga finaliza, entonces el sistema confirma al usuario que los archivos fueron recibidos.

Post-it relacionados:
- P-42
- P-16
- P-27

### HU 3
**Descripción**: Como cliente quiero subir mis antecedentes manualmente para solicitar un préstamo

Criterios de aceptación:
- Dado que el cliente quiere solicitar un préstamo, cuando ingresa sus antecedentes manualmente en el formulario, entonces el sistema guarda la información ingresada.
- Dado que el cliente completó sus antecedentes manuales, cuando envía la información, entonces el sistema la deja disponible para continuar con la solicitud.

Post-it relacionados:
- P-17

### HU 4
**Descripción**: Como cliente quiero que me informen de las probabilidades de aprobación del préstamo para que aprueben el prestamo.

Criterios de aceptación:
- Dado que el cliente completó la información requerida, cuando consulta su solicitud, entonces el sistema muestra la probabilidad estimada de aprobación del préstamo.
- Dado que el sistema calcula la probabilidad de aprobación, cuando entrega el resultado al cliente, entonces presenta la información de forma clara y comprensible.

Post-it relacionados:
- P-29
- P-39

### HU 5
**Descripción**: Como cliente que busca tomar un préstamo quiero una simulación recomendada para saber qué monto es más probable que me aprueben.

Criterios de aceptación:
- Dado que el cliente ingresa sus datos para simular un préstamo, cuando solicita una recomendación, entonces el sistema muestra un monto sugerido con mayor probabilidad de aprobación.
- Dado que el sistema genera una simulación recomendada, cuando el cliente revisa el resultado, entonces puede identificar fácilmente el monto, cuota y plazos recomendados.


Post-it relacionados:
- P-34


## 3- Estimación de Esfuerzo (Planning Poker)

[cite_start]Para estimar el esfuerzo de las 5 nuevas Historias de Usuario identificadas, el equipo utilizó la metodología de **Planning Poker**[cite: 44]. 

### Escala de Story Points
[cite_start]Se ha establecido una escala de puntos basada en la secuencia de Fibonacci, limitada al rango solicitado por el proyecto (**1 a 8**)[cite: 45]:
* **1-2:** Tareas simples (formularios básicos, textos estáticos).
* **3-5:** Complejidad media (lógica de negocio, integración de APIs).
* **8:** Complejidad alta (algoritmos complejos, optimización de datos).

### Tabla de Estimaciones
| ID | Título de la Historia de Usuario | Story Points | Justificación |
| :--- | :--- | :---: | :--- |
| **HU 1** | Simulaciones personalizadas | **5** | Requiere lógica de cálculo financiero dinámico según datos del usuario. |
| **HU 2** | Subida de documentos digital | **3** | Implementación de carga de archivos y manejo de almacenamiento. |
| **HU 3** | Carga manual de antecedentes | **2** | Desarrollo de formularios estándar para persistencia de datos. |
| **HU 4** | Información de probabilidades | **5** | Implementación del algoritmo que determina el riesgo del préstamo. |
| **HU 5** | Simulación recomendada | **8** | Alta complejidad técnica por el motor de optimización de montos sugeridos. |

> **Nota:** La HU con mayor puntaje (HU 5) ha sido priorizada para su desarrollo inmediato debido a su alto impacto en el valor del negocio.

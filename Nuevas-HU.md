# HU 1
**Descripción**: Como usuario registrado de la aplicación quiero simulaciones personalizadas para maximizar las probabilidades de aprobación del crédito.

### 🔹 Criterios de aceptación:
- **Dado que** el usuario está registrado y ha ingresado sus datos financieros,**cuando** solicita una simulación, **entonces** el sistema muestra una simulación personalizada de crédito.
- **Dado que** el sistema genera una simulación personalizada, **cuando** el usuario revisa el resultado, **entonces** puede ver una estimación de sus probabilidades de aprobación.

Post-it relacionados:
- P-26
- P-29

Testing:
- **Prueba 1:**

**Objetivo**: Verificar que un usuario autenticado pueda solicitar una recomendación personalizada de crédito.

**Estado**: Aprobado.


- **Prueba 2:**

**Objetivo**: Verificar que el sistema rechace la solicitud de recomendación cuando el usuario no envía token de autenticación.

**Estado**: Rechazado.

**Notas**: Se rechaza ya que el sistema no rechaza la solicitud si no te encuentras autentificado.


# HU 2
**Descripción**: Como usuario que va a solicitar un préstamo quiero subir todos los documentos de forma digital para agilizar la solicitud.

### 🔹 Criterios de aceptación:
- **Dado que** el usuario está en el proceso de solicitud, **cuando** selecciona sus documentos y los carga en la plataforma, **entonces** el sistema adjunta los archivos correctamente a la solicitud.
- **Dado que** los documentos fueron subidos, **cuando** la carga finaliza, **entonces** el sistema confirma al usuario que los archivos fueron recibidos.

Post-it relacionados:
- P-42
- P-16
- P-27

# HU 3
**Descripción**: Como cliente quiero subir mis antecedentes manualmente para solicitar un préstamo

### 🔹 Criterios de aceptación:
- **Dado que** el cliente quiere solicitar un préstamo, **cuando** ingresa sus antecedentes manualmente en el formulario, **entonces** el sistema guarda la información ingresada.
- **Dado que** el cliente completó sus antecedentes manuales, **cuando** envía la información, **entonces** el sistema la deja disponible para continuar con la solicitud.

Post-it relacionados:
- P-17

# HU 4
**Descripción**: Como cliente quiero que me informen de las probabilidades de aprobación del préstamo para que aprueben el prestamo.

### 🔹 Criterios de aceptación:
- **Dado que** el cliente completó la información requerida, **cuando** consulta su solicitud, **entonces** el sistema muestra la probabilidad estimada de aprobación del préstamo.
- **Dado que** el sistema calcula la probabilidad de aprobación, **cuando** entrega el resultado al cliente, **entonces** presenta la información de forma clara y comprensible.

Post-it relacionados:
- P-29
- P-39

# HU 5
**Descripción**: Como cliente que busca tomar un préstamo quiero una simulación recomendada para saber qué monto es más probable que me aprueben.

### 🔹 Criterios de aceptación:
- **Dado que** el cliente ingresa sus datos para simular un préstamo, **cuando** solicita una recomendación, **entonces** el sistema muestra un monto sugerido con mayor probabilidad de aprobación.
- **Dado que** el sistema genera una simulación recomendada, **cuando** el cliente revisa el resultado, **entonces** puede identificar fácilmente el monto, cuota y plazos recomendados.


Post-it relacionados:
- P-34

Testing:
- **Prueba 1:**

**Objetivo**: Verificar que un usuario autenticado pueda obtener una simulación recomendada correctamente.

**Estado**: Aprobado.


- **Prueba 2:**

**Objetivo**: Verificar que el sistema ajuste correctamente la simulación recomendada cuando el usuario ingresa un menor nivel de ingreso.

**Estado**: Aprobado.

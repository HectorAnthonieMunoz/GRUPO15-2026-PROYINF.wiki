En esta sección se presentan los diagramas de secuencia que describen las diferentes etapas del flujo de un crédito. Cada diagrama muestra la interacción entre los actores y sistemas involucrados en cada fase, desde la simulación inicial hasta la conexión con el módulo de pagos.

### 1. Simulación de Crédito
**Historia de Usuario:** `H001: Simulación` 
 
Representa el flujo donde el cliente simula condiciones del crédito antes de realizar la solicitud.

<img width="399" height="341" alt="simulador drawio (2)" src="https://github.com/user-attachments/assets/e8688f64-4e8e-4652-b032-29ef1cf59492" />

### 2. Solicitud y Evaluación
**Historia de Usuario:** `H002B: Solicitud/Evaluación` 

Muestra cómo se procesa la solicitud, se evalúa el riesgo y se toma la decisión de aprobación o rechazo.

<img width="1167" height="537" alt="Solicitud_Evaluacion drawio (1)" src="https://github.com/user-attachments/assets/3f38b023-d960-43e2-8679-2cb9076cbe4e" />

### 3. Campaña de Preaprobación
**Historia de Usuario:**`H000: Campaña de Preaprobación`  

Describe el flujo cuando existe una campaña de crédito preaprobado para el cliente.

<img width="1401" height="811" alt="Captura de pantalla 2025-09-27 224009" src="https://github.com/user-attachments/assets/4c1c513a-8668-4d5f-a9d3-18105a6d865f" />



### 4. Firma de Documentos
**Historia de Usuario:** `H004: Firma Documentos/Desembolso`  

Ilustra el proceso de firma de documentos una vez aprobado el crédito.

<img width="872" height="707" alt="image" src="https://github.com/user-attachments/assets/98a389df-ba1f-4a4c-a5e4-a055aaa73eef" />


### 5. Conexión con Pago
**Historia de Usuario:** `H004: Cobranza/Pago de Cuotas`  

Muestra cómo la des-firma se conecta con el módulo de pagos para completar el proceso.


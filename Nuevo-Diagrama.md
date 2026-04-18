# Diagrama de Contexto

### Actores y Roles en el Sistema

| Actor | Rol en el Sistema |
| :--- | :--- |
| **Persona Natural** (Solicitante/Consumidor) | Interactúa con el sistema enviando solicitudes de préstamo, antecedentes y documentos digitales. A cambio, recibe campañas de pre-aprobación, simulaciones de crédito, resultados de su solicitud (aprobación/rechazo), contratos firmados y avisos de cobranza. |
| **Entidad de Fondeo** | Provee la liquidez necesaria para los préstamos. Recibe solicitudes de fondeo detallando montos y plazos, y entrega aprobaciones de fondeo junto con las condiciones específicas de disponibilidad (límites y tasas). |
| **Sistema de Antecedentes** | Entidad externa (como DICOM o Equifax) que proporciona informes financieros, scores crediticios y flags de morosidad tras recibir una solicitud basada en el RUT o identificación del cliente. |
| **Servicio de Validación de Documentos** | Encargado de procesar los documentos digitales subidos por el cliente para extraer datos relevantes y validar la autenticidad de la documentación presentada. |
| **Entidad Certificadora** | Gestiona el flujo de firma digital avanzada (e.g., FirmaGob, E-Certchile). Recibe documentos para firma y retorna los archivos firmados digitalmente junto con las constancias de firma correspondientes. |
| **Sistema Autenticador** | Valida la identidad del usuario (mediante ClaveÚnica o Biometría) antes de procesos críticos como la firma digital, enviando el resultado de la validación (éxito/fallo) al sistema central. |
| **Sistema de Pago** | Gestiona los flujos monetarios finales. Recibe la iniciación de cobros o débitos automáticos y retorna confirmaciones de pago, estados de transacción o reversos (e.g., Transbank, MercadoPago). |

<img width="1082" height="852" alt="diagrama de contexto final drawio" src="https://github.com/user-attachments/assets/c2b18320-9931-4487-96c0-b6023569cb35" />

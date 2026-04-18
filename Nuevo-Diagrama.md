# Diagrama de Contexto

## Matriz de Interacciones: Diagrama de Contexto

| Entidad Externa | Entradas al Sistema (In) | Salidas del Sistema (Out) |
| :--- | :--- | :--- |
| **Persona Natural** | Solicitud, antecedentes y documentos. | Simulaciones, contratos e info de desembolso. |
| **Entidad de Fondeo** | Aprobación de fondeo y condiciones. | Solicitud de fondeo (monto/plazo). |
| **Sistema Antecedentes** | Informes, scores y flags de morosidad. | Solicitud de informes (RUT). |
| **Servicio Validación** | Datos extraídos y validación. | Documentos digitales del cliente. |
| **Entidad Certificadora** | Documentos firmados y constancias. | Documentos a firmar o licitaciones. |
| **Sistema Autenticador** | Resultado de validación (éxito/fallo). | Petición de autenticación de identidad. |
| **Sistema de Pago** | Confirmación de pago y estado. | Iniciación de cobros automáticos. |

<img width="1082" height="852" alt="diagrama de contexto final drawio" src="https://github.com/user-attachments/assets/c2b18320-9931-4487-96c0-b6023569cb35" />

# Modelo de Dominio
## Diccionario de Entidades: Modelo de Dominio

| Entidad | Propósito | Atributos/Relaciones Clave |
| :--- | :--- | :--- |
| **Consumidor** | Cliente central del sistema. | Rut, Nombre, Scoring, Carpeta Digital. |
| **Simulación** | Cálculo previo de condiciones. | Monto, Cuotas, Probabilidad de Aprobación. |
| **Oferta Personalizada** | Propuesta óptima sugerida. | Monto sugerido, Plazo sugerido, Cuotas. |
| **Solicitud** | Documento de petición formal. | Antecedentes, Reglas de Admisión, Firma Digital. |
| **Crédito / Préstamo** | Producto otorgado final. | Spread, Tasa, Total a Pagar, Estado. |
| **Carpeta Digital** | Repositorio de documentos. | Documentos, Estado Documentos. |
| **Pago Préstamo** | Registro de transacciones. | Tipo de Transacción, Producto a pagar. |

<img width="1566" height="1109" alt="modelo de dominio final drawio" src="https://github.com/user-attachments/assets/2a3cbe7a-1801-4db6-aef1-9cd5c7ce2708" />

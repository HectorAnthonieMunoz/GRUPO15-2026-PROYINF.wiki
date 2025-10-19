<h3><strong>Descripción y Objetivo del Modelo de Dominio (versión ajustada)</strong></h3>
<p>Este modelo de dominio representa una visión conceptual del <strong>sistema de préstamos de consumo digitales</strong>, cuyo propósito es identificar las principales entidades del negocio y sus relaciones dentro del proceso de originación, evaluación y desembolso de créditos.</p>
<p>El modelo actúa como una <strong>herramienta de comunicación entre el equipo de desarrollo y los ayudantes del curso</strong>, permitiendo entender cómo se conectan los elementos funcionales del negocio sin incluir detalles técnicos, arquitectónicos ni de implementación.</p>
<p>Por esta razón, se excluyen componentes propios del <strong>core bancario</strong> o de la <strong>operación financiera posterior</strong>, tales como la gestión de cuotas, productos asociados o consolidación contable. Dichos aspectos pertenecen a la capa de software o arquitectura técnica, que se abordará en etapas posteriores del diseño lógico o físico del sistema.</p>
<hr>
<h3><strong>Aspectos destacados del modelo de dominio</strong></h3>

Entidad | Aspecto destacado
-- | --
Campaña | Inicia el flujo comercial a través de la segmentación de clientes, canales digitales (email, SMS, call center) y beneficios ofrecidos.
Solicitud | Representa la petición formal del consumidor, integrando antecedentes, evaluación de riesgo y reglas de admisión.
Simulación | Permite al consumidor estimar condiciones del préstamo (monto, cuotas, tasas) antes de generar la solicitud.
Crédito/Préstamo | Define el producto financiero otorgado, incluyendo monto, tasas, estado y método de desembolso.
Entidad de Fondeo | Representa las instituciones que proveen liquidez (bancos, AFP, fondos de inversión), con sus condiciones de fondeo.
Consumidor | Actor principal del sistema, identificado por sus datos personales y su relación con cuentas, vales vista y solicitudes.
Desembolso de Préstamo | Agrupa los medios a través de los cuales se materializa el crédito otorgado.
Cuenta Institucional | Medio de desembolso directo del crédito hacia una cuenta bancaria registrada.
Vale Vista | Alternativa de desembolso físico o digital con control de emisión, estado y emisor.
Pago Préstamo | Registra transacciones de pago asociadas a la amortización del crédito.
Carpeta Digital | Contenedor de documentos y evidencia del proceso, donde se almacenan contratos, comprobantes y firmas.
Firma Digital | Proceso de validación y certificación electrónica, emitido por un proveedor autorizado, que garantiza la autenticidad de los documentos generados en el proceso crediticio.

### Modelo de Dominio
<img width="972" height="1052" alt="Modelo de Dominio_F drawio" src="https://github.com/user-attachments/assets/f45d0fdd-db87-4858-9124-2cc67daac648" />

<p align='center'>
  <a href='./home' style='text-decoration:none;'>
    <img src='https://img.shields.io/badge/Volver%20a%20Home-blue?style=for-the-badge' alt='Volver a Home'>
  </a>
</p>

### Entidades Principales
- **Cliente (Persona Natural)**: Datos personales, antecedentes financieros.
- **Préstamo**: Monto, plazo, tasa, estado.
- **Evaluación**: Puntaje de scoring, reglas de riesgo.
- **Documento**: Contrato, pagaré, firma digital.
- **Pago**: Cuotas, estado, canal de pago.

### Relaciones entre Entidades
- Un Cliente (Persona Natural) puede tener múltiples Préstamos.
- Cada Préstamo está asociado a una Evaluación.
- Cada Préstamo genera Documentos que deben ser firmados.
- Cada Préstamo tiene múltiples Pagos.

### Diagrama de Dominio
<img width="721" height="478" alt="Diagrama sin título drawio (1)" src="https://github.com/user-attachments/assets/f9ff3360-16d5-4b8c-9044-f74ca4c31701" />

<p align='center'>
  <a href='./home' style='text-decoration:none;'>
    <img src='https://img.shields.io/badge/Volver%20a%20Home-blue?style=for-the-badge' alt='Volver a Home'>
  </a>
</p>

## Actores Principales

| Actor                             | Rol en el sistema                                                                 |
|----------------------------------|------------------------------------------------------------------------------------|
| Persona Natural                        | Solicita el préstamo, entrega antecedentes, firma documentos y realiza pagos.     |
| Sistema de Evaluación de Riesgo  | Procesa los antecedentes de la persona natural y determina el puntaje de riesgo.            |
| Sistema Autentificador           | Valida la identidad de la persona natural mediante biometría o clave única.                 |
| Entidad Certificadora | Realiza la firma digital avanzada de los documentos del préstamo como eCert Chile.              |
| Sistema de Pago                  | Procesa el pago de cuotas del préstamo a través de portales como Transbank o Servipag. |

---

### Diagrama de Contexto

```
 Los siguientes cambios fueron realizados respecto al Hito 1 para mejorar la coherencia del diagrama de contexto y cumplir con los criterios de evaluación.

 - Se eliminó el actor “Comunicación” por no tener interacción directa con el sistema.
 - Se reemplazó “Antecedentes” por “Persona Natural”, ya que el sistema no interactúa con conceptos abstractos.
 - Se corrigió la dirección de las flechas para reflejar que el sistema solicita y recibe información de la persona natural.
 - Se agregaron actores faltantes: “Sistema de Pago” y “Entidad Certificado”.
 - Se eliminaron conexiones entre actores, manteniendo solo interacción directa con el sistema.
 - Se mejoraron los nombres de los actores para reflejar mejor su rol en el negocio.
```


![Diagrama de Contexto](https://github.com/user-attachments/assets/7d89d0ed-9607-43c1-801e-dcb20b977a7f)

### Flujo de Interacciones

| Origen → Destino                     | Acción                                                                 |
|-------------------------------------|------------------------------------------------------------------------|
| Persona Natural → Sistema                   | Solicita préstamo, entrega antecedentes, firma documentos, realiza pagos. |
| Sistema → Persona Natural                  | Envía simulación, aprobación/rechazo, contrato, desembolso, avisos de cobranza. |
| Sistema → Evaluación de Riesgo      | Envía antecedentes de la persona natural.                                       |
| Evaluación de Riesgo → Sistema      | Devuelve scoring y decisión.                                          |
| Sistema → Autentificador            | Envía datos biométricos o clave única.                                |
| Autentificador → Sistema            | Devuelve validación de identidad.                                     |
| Sistema → Entidad Certificadora     | Envía documentos a firmar.                                            |
| Entidad Certificadora → Sistema     | Devuelve firma digital certificada.                                   |
| Sistema → Sistema de Pago           | Envía información de cuotas.                                          |
| Sistema de Pago → Sistema           | Devuelve confirmación de pago.                                        |



---

<p align='center'>
  <a href='./home' style='text-decoration:none;'>
    <img src='https://img.shields.io/badge/Volver%20a%20Home-blue?style=for-the-badge' alt='Volver a Home'>
  </a>
</p>
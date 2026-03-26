# 📋 BACKLOG DE HISTORIAS DE USUARIO

---

# HU000: Campaña de preaprobación #1
> **Descripción:**
> Como persona que no buscaba préstamos activamente,
> Quiero recibir ofertas de préstamos con montos preaprobados,
> Para conocer mis opciones financieras con esta empresa.

### 🔹 Criterios de aceptación:
* **Dado que** el cliente es preaprobado,
* **Cuando** elija aceptar el préstamo,
* **Entonces** el sistema acreditará el monto aprobado en la cuenta seleccionada por el cliente.
* **Dado que** el cliente puede elegir un monto menor al aprobado,
* **Cuando** lo indique durante el proceso de aceptación,
* **Entonces** el sistema ajustará el monto otorgado según la selección del cliente.

### 💰 Valor para el negocio:
Permite captar clientes pasivos mediante campañas digitales, acelerando el proceso de otorgamiento sin evaluación de riesgo.

### 📝 Detalles adicionales:
* Requiere certificación y autenticación del cliente.
* Se omite la evaluación de riesgo.
* Se usan canales digitales para marketing y comunicación.

---

# HU001: Simulación #2:
> **Descripción:**
> Como persona interesada en solicitar un préstamo,
> Quiero conocer las opciones de préstamo que tengo disponibles, el monto y las cuotas,
> Para eliminar dudas, evitar confusión a futuro y organizarme con los pagos.

### 🔹 Criterios de aceptación:
* **Dado que** el cliente ha accedido al simulador,
* **Cuando** ingrese los datos correspondientes,
* **Entonces** el sistema mostrará la modalidad del préstamo disponible según la información ingresada.
* **Dado que** el cliente ha ingresado el monto, número de cuotas y fechas,
* **Cuando** el sistema procese la simulación,
* **Entonces** el sistema mostrará el valor de las cuotas, las tasas de interés y los costos adicionales.

### 💰 Valor para el negocio:
Facilita la toma de decisiones del cliente y mejora la conversión hacia la solicitud formal.

---

# HU002: Solicitud/Evaluación #3:
> **Descripción:**
> Como persona lista para solicitar un préstamo,
> Quiero saber si tendré acceso a un préstamo en esta empresa,
> Para saber si puedo optar al préstamo.

### 🔹 Criterios de aceptación:
* **Dado que** el cliente ha entregado la documentación necesaria,
* **Cuando** el sistema apruebe o rechace la solicitud,
* **Entonces** el sistema enviará una notificación al cliente informando el resultado de la evaluación.
* **Dado que** el cliente ha completado la simulación,
* **Cuando** el sistema evalúe el perfil crediticio,
* **Entonces** el sistema mostrará o enviará una notificación indicando si el cliente puede avanzar a la firma de documentos.

### 💰 Valor para el negocio:
Permite filtrar solicitudes viables y preparar el proceso de firma y desembolso.

### 📝 Detalles adicionales:
* Incluye monto, cuotas, fechas de pago.
* Se informa sobre cuotas, tasas, costos.
* Apunta a la firma de documentos.

---

# HU004: Firma de Documentos / Desembolso #4:
> **Descripción:**
> Como persona lista para recibir un préstamo,
> Quiero firmar los documentos necesarios y verificar mi identidad,
> Para concretar el servicio de préstamo y recibir el monto.

### 🔹 Criterios de aceptación:
* **Dado que** los documentos y la autenticación han sido enviados correctamente,
* **Cuando** el sistema procese la información,
* **Entonces** el sistema enviará una confirmación indicando que el préstamo ha sido aprobado y se procederá al desembolso.
* **Dado que** se han validado todos los pasos anteriores,
* **Cuando** el sistema cree la operación en el sistema Core,
* **Entonces** el sistema realizará la transferencia del monto aprobado a la cuenta del cliente.

### 💰 Valor para el negocio:
Formaliza el préstamo y activa el flujo financiero, asegurando trazabilidad y cumplimiento.

### 📝 Detalles adicionales:
* Autenticación incluye biometría facial y clave única.
* Documentos se guardan y envían por correo.
* Desembolso solo a cuentas personales.

---

# HU005: Cobranza / Pago de cuotas #5
> **Descripción:**
> Como persona endeudada con un préstamo,
> Quiero pagar y estar al tanto del estado de mi préstamo,
> Para estar seguro que los pagos se están efectuando y no atrasarme.

### 🔹 Criterios de aceptación:
* **Dado que** el cliente ha pagado una cuota válida,
* **Cuando** el sistema procese el pago,
* **Entonces** el sistema enviará una confirmación de pago por correo electrónico al cliente.
* **Dado que** el cliente no ha pagado la cuota del mes,
* **Cuando** falte menos de una semana para la fecha de vencimiento,
* **Entonces** el sistema enviará un mensaje al cliente informando sobre el próximo vencimiento.
* **Dado que** el cliente tiene una cuota vencida,
* **Cuando** hayan transcurrido siete días desde el último aviso,
* **Entonces** el sistema enviará un mensaje al cliente informando sobre la deuda pendiente.

### 💰 Valor para el negocio:
Mejora la gestión de cobranza y reduce la morosidad mediante recordatorios automatizados.

### 📝 Detalles adicionales:
* Pagos deben seguir reglas definidas y hacerse por portales.
* Se informa al sistema Core.
* Mensajes incluyen opciones disponibles.

---

# HU006: Usuario sin productos #9:
> **Descripción:**
> Como persona interesada en solicitar un préstamo,
> Quiero simular un crédito sin necesidad de registrarme,
> Para saber si puedo optar a un préstamo en esta institución.

### 🔹 Criterios de aceptación:
* **Dado que** el usuario no está registrado,
* **Cuando** realiza una simulación,
* **Entonces** el sistema guarda la información localmente y muestra los resultados con tasas ajustadas por scoring inicial.
* **Dado que** el usuario decide avanzar con una simulación,
* **Cuando** completa el registro e inicia sesión,
* **Entonces** el sistema lo redirige automáticamente a su dashboard, avisandole con una notificación que su simulación se encuentra guardada en su historial de simulaciones.

### 💰 Valor para el negocio:
Permite captar nuevos clientes mediante simulaciones rápidas, filtrar perfiles viables y facilitar el proceso de registro y solicitud.

### 📝 Detalles adicionales:
* Las simulaciones incluyen monto, cuotas, fechas de pago.
* Se informa sobre tasas, costos y condiciones.
* El historial de simulaciones se guarda en caché local hasta que el usuario se registre.
* Apunta a la firma de documentos tras la solicitud.

---

# HU007: Usuario con productos #10:
> **Descripción:**
> Como cliente actual de la institución financiera,
> Quiero simular y solicitar nuevos créditos desde mi sesión,
> Para aprovechar mis condiciones preferentes y gestionar nuevas solicitudes fácilmente.

### 🔹 Criterios de aceptación:
* **Dado que** el cliente ya tiene productos registrados,
* **Cuando** realiza una simulación,
* **Entonces** el sistema utiliza su historial para ofrecer tasas preferentes y condiciones personalizadas.
* **Dado que** el cliente decide avanzar con la solicitud,
* **Cuando** completa el formulario,
* **Entonces** el sistema evalúa el perfil y muestra si puede avanzar a la firma de documentos.

### 💰 Valor para el negocio:
Fomenta la fidelización de clientes actuales, agiliza el proceso de solicitud y mejora la conversión de créditos.

### 📝 Detalles adicionales:
* Las simulaciones incluyen monto, cuotas, fechas de pago.
* Se informa sobre tasas, costos y beneficios exclusivos.
* El dashboard muestra productos activos y nuevas simulaciones.
* Apunta a la firma de documentos y desembolso rápido.

---

# HU008: Crear auth que separe roles en la aplicación #11:
> **Descripción:**
> Como usuario de la aplicación,
> Quiero que el sistema de autenticación distinga entre los roles de cliente sin registro, cliente del negocio y cliente super usuario,
> Para que cada uno acceda a las funcionalidades que le corresponden según su perfil.

### 👥 Roles definidos:
* **Cliente sin registro:** puede realizar simulaciones y ver su historial local, pero debe registrarse para solicitar un crédito.
* **Cliente del negocio:** acceso completo a simulaciones con condiciones preferentes, historial de productos y gestión de solicitudes.
* **Cliente super usuario:** acceso a funcionalidades administrativas, gestión de clientes, visualización de métricas y configuración del sistema.

### 🔹 Criterios de aceptación:
* **Dado que** un usuario accede a la aplicación,
* **Cuando** el sistema identifica su rol,
* **Entonces** se habilitan las funcionalidades correspondientes en el dashboard.
* **Dado que** un cliente sin registro realiza una simulación,
* **Entonces** puede ver su historial local, pero no puede avanzar con la solicitud sin registrarse.
* **Dado que** un cliente del negocio realiza una simulación,
* **Entonces** el sistema utiliza su historial para ofrecer condiciones personalizadas y permitir la solicitud directa.
* **Dado que** un cliente super usuario accede a la aplicación,
* **Entonces** puede visualizar y administrar solicitudes, clientes y configuraciones del sistema.

### 💰 Valor para el negocio:
* Permite segmentar la experiencia según el tipo de usuario.
* Incentiva el registro de nuevos clientes al ofrecer funcionalidades adicionales.
* Mejora la seguridad y organización del sistema.
* Facilita la gestión interna y la conversión de clientes.

---

# HU009: Integración con Servicio Externo de Validación de Documentos #13:
> **Descripción:**
> Como usuario que está solicitando un préstamo, 
> Quiero que el sistema envíe mis documentos a la entidad externa encargada de validarlos, 
> Para recibir una confirmación rápida de si mis documentos cumplen con los requisitos.

### 🔹 Criterios de aceptación:
* **Dado que** el cliente ha subido los documentos requeridos,
* **Cuando** el cliente confirme el envío,
* **Entonces** el sistema enviará los archivos a la API externa utilizando el formato y los endpoints definidos por el proveedor.
* **Dado que** la API externa procesa los documentos enviados,
* **Cuando** la API devuelva el estado correspondiente (“válido”, “inválido”, “ilegible” o “faltante”),
* **Entonces** el sistema mostrará dicho estado al cliente en la pantalla correspondiente de la solicitud.
* **Dado que** la API externa puede fallar durante el procesamiento,
* **Cuando** el sistema reciba un error (como timeout, error 500 o formato inválido),
* **Entonces** el sistema informará al cliente del problema y permitirá reintentar el envío más tarde.
* **Dado que** el cliente desea continuar con la solicitud del préstamo,
* **Cuando** la API externa indique que todos los documentos están correctamente validados,
* **Entonces** el sistema habilitará el siguiente paso del flujo para que el cliente continúe con la evaluación y firma.

### 💰 Valor para el negocio:
* Reduce el costo operativo al delegar la validación a un tercero especializado.
* Acelera el proceso de solicitud sin requerir validación manual.
* Permite mantener un flujo 100% digital sin validar documentos internamente.
* Mejora la experiencia del usuario al mostrar estados claros y automatizados.

### 📝 Detalles adicionales:
* La API externa puede ser de OCR, antifraude o verificación documental.
* La aplicación solo actúa como integrador.
* Se debe almacenar el estado devuelto por la API.
* Se puede aplicar polling o webhook para actualización de estados.
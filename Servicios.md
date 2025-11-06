# Servicios del Sistema

## Stack PERN

En el desarrollo del prototipo se ha utilizado un **stack PERN** (PostgreSQL, Express.js, React y Node.js), lo que permite una arquitectura robusta y escalable para la implementación de servicios web. Las APIs desarrolladas por el equipo se integran directamente en esta estructura, facilitando la comunicación entre el frontend y el backend, así como con la base de datos.

A continuación, se presenta una imagen que resume el funcionamiento general de estos servicios dentro del sistema:

![Funcionamiento de Stack PERN](https://github.com/user-attachments/assets/4df536df-289c-456c-aaf7-013f466149a2)

---

## Integración con API externa

En cuanto a la conexión con una **API externa**, se tiene en vista usar el sistema de pagos de **Transbank**, cuyos detalles se pueden encontrar en:  
https://www.transbankdevelopers.cl/referencia/webpay#webpay-plus

Los endpoints para el entorno de pruebas del proyecto se encuentran en:

```
Host: https://webpay3gint.transbank.cl
```

Para hacer uso de estos servicios, es necesario contar con:
- **Tbk-Api-Key-Id**: identificación del comercio.  
- **Tbk-Api-Key-Secret**: autorización de Transbank para usar su servicio.

Estas credenciales deben definirse en las variables de entorno del microservicio correspondiente (no en el frontend). A modo de ejemplo, la implementación en el servicio **pagos** podría ser:

```js
app.post("/pagar", async (req, res) => {
  const response = await fetch("https://webpay3gint.transbank.cl/rswebpaytransaction/api/webpay/v1.2/transactions", {
    method: "POST",
    headers: {
      "Tbk-Api-Key-Id": process.env.TBK_API_KEY_ID,
      "Tbk-Api-Key-Secret": process.env.TBK_API_KEY_SECRET,
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      buy_order: "orden123",
      session_id: "sesion123",
      amount: 1000,
      return_url: "https://miwebpage.com/resultado"
    })
  });

  const data = await response.json();
  res.json(data);
});
```

Esta operación retorna una **URL** para completar el pago y un **token** único de la transacción, que posteriormente puede confirmarse con `Transaction.commit(token)`.

---

## Comunicación con Transbank

La comunicación con Transbank también es de tipo **HTTP/REST**, por lo que, al efectuar una solicitud, nuestro microservicio `pagos` actúa como **cliente**.  

El flujo de comunicación entre `pagos` y Transbank sigue la siguiente estructura:

![Flujo de comunicación](https://github.com/user-attachments/assets/b802d785-37db-4a9a-aba8-1b249b483b6a)

---

## Consideraciones
Para reflejar este modo de diseño, se tuvo que modificar la estructura original del proyecto y recrear el codigo.

---

## Integración con API interna

Como ejemplo de un servicio interno desarrollado por el equipo, se implementó el microservicio de simulación, encargado de calcular los parámetros de un préstamo según los datos ingresados por el usuario.
Este servicio forma parte del backend , y se comunica con el frontend mediante solicitudes HTTP/REST.

La implementación del controlador correspondiente se muestra a continuación:
```js
const express = require('express');
const router = express.Router();
const path = require('path');
const Simulador = require('../services/simulador'); 

router.get('/', (req, res) => {
  res.sendFile(path.join(__dirname, '../views/simulador.html'));
});

router.post('/simular', (req, res) => {
  const { monto, cuotas, mespago, diapago, seguro } = req.body;

  const sim = new Simulador(monto, cuotas, mespago, diapago, seguro);
  sim.simular();

  res.json(sim); //retorna objeto con valores
});

module.exports = router;
```

---

### Comunicación frontend y Microservicio

La comunicación entre el frontend y este microservicio interno se realiza mediante solicitudes HTTP en formato REST, siguiendo el siguiente flujo:

1. El usuario completa los datos del préstamo en la interfaz React.  
2. El frontend realiza una solicitud `POST` al endpoint `/simular`.  
3. El backend procesa la solicitud usando la clase `Simulador` y calcula el resultado.  
4. El microservicio retorna la respuesta en formato JSON.  
5. El frontend muestra los valores calculados (por ejemplo, monto total, intereses y cuota mensual).

### Endpoints principales

| Método | Ruta | Descripción | Tipo de comunicación |
|:-------|:------|:-------------|:--------------------|
| `GET` | `/` | Devuelve la vista HTML del simulador, que permite al usuario ingresar los datos del préstamo. | HTTP |
| `POST` | `/simular` | Recibe los datos del préstamo desde el frontend (`monto`, `cuotas`, `mespago`, `diapago`, `seguro`), ejecuta los cálculos correspondientes y retorna un objeto JSON con los resultados de la simulación. | HTTP/REST |


En el desarrollo del prototipo se ha utilizado un **stack PERN** (PostgreSQL, Express.js, React y Node.js), lo que permite una arquitectura robusta y escalable para la implementación de servicios web. Las APIs desarrolladas por el equipo se integran directamente en esta estructura, facilitando la comunicación entre el frontend y el backend, así como con la base de datos. A continuación, se presenta una imagen que resume el funcionamiento general de estos servicios dentro del sistema:


<img width="1200" height="523" alt="Funcionamiento de Stack PERN" src="https://github.com/user-attachments/assets/4df536df-289c-456c-aaf7-013f466149a2" />
### ## # # # # # # # # # Integración con API externa # 
En cuanto a la conección con una API externa, se tiene en vista usar el sistema se pago de transbank, cuyos detalles se pueden encontrar en https://www.transbankdevelopers.cl/referencia/webpay#webpay-plus.
Los endpoints para el testeo del proyecto se almacenan en Host: https://webpay3gint.transbank.cl, para hacer uso de ellas se debe poseer una clave Tbk-Api-Key-Id, que corresponde a la identificación del comercio, y una clave Tbk-Api-Key-Secret, que corresponde a la autorización de transback para usar su servicio. Estos van en el archivo routes de cada microservicio, un ejemplo de la implementacion en pagos seria:

app.post("/pagar", async (req, res) => {
  const response = await fetch("https://webpay3gint.transbank.cl/rswebpaytransaction/api/webpay/v1.2/transactions", {
    method: "POST",
    headers: {
      "Tbk-Api-Key-Id": "67676767",
      "Tbk-Api-Key-Secret": "63S8733K823178B481273I4823474D34829I",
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
Esto retorna una URL por la cual el usuario completará el pago, como tambien una clave (o token) unica de la transacción, que luego se puede confirmar con Transaction.commit(clave). 

La comunicación de transbank tambien es de HTTP/REST, de forma que al hacer un pedido, nuestro microservicio "pagos" se vuelve el cliente. 
El flujo de comunicación entre pagos y transbank sigue la siguiente estructura:
<img width="417" height="171" alt="Flujo de comunicación" src="https://github.com/user-attachments/assets/b802d785-37db-4a9a-aba8-1b249b483b6a" />


# Primera prueba
### Endpoint probado "POST /api/recommendation"
### Historia de usuario asociada 
* HU1: Como usuario registrado de la aplicación quiero simulaciones personalizadas para maximizar las probabilidades de aprobación del crédito.
### Post-it asociados
* P-26
* P-29
## Primer caso de prueba 
**Nombre:** "test_recommendation_success"

### Objetivo
Verificar que un usuario autenticado pueda solicitar una recomendación personalizada de crédito.

### Contexto de ejecucion
Para ejecutar esta prueba es necesario que los microservicios auth y simulacion estén levantados. En setUpClass() se registra un usuario de prueba, se realiza login y se obtiene un token JWT válido, el cual se utiliza para consumir el endpoint.

### Datos de entrada

| Parámetro | Valor |
|----------|-------|
| Authorization | Bearer `<token válido>` |
| ingreso | 1000000 |

### Resultado esperado

| Elemento | Valor esperado |
|----------|----------------|
| Código HTTP | 200 OK |
| cuota | 300000 |
| monto | 7200000 |
| plazo | 24 |

### Resultado obtenido

| Elemento | Valor obtenido |
|----------|----------------|
| Código HTTP | 200 OK |
| cuota | 300000 |
| monto | 7200000 |
| plazo | 24 |

La prueba fue exitosa y el endpoint retornó código HTTP 200 con los valores esperados.

### Estado 
Aprobado

## Segundo caso de prueba 
**Nombre:** "test_recommendation_without_token"

### Objetivo
Verificar que el sistema rechace la solicitud de recomendación cuando el usuario no envía token de autenticación.

### Contexto de ejecucion
Para ejecutar esta prueba es necesario que los microservicios auth y simulacion estén levantados. En setUpClass() se registra un usuario de prueba, se realiza login y se obtiene un token JWT válido, el cual se utiliza para consumir el endpoint.

### Datos de entrada

| Parámetro | Valor |
|----------|-------|
| Authorization | No enviado |
| ingreso | 1000000 |

### Resultado esperado

| Elemento | Valor esperado |
|----------|----------------|
| Código HTTP | 401 Unauthorized |
| Mensaje | "Usuario no autenticado" |

### Resultado obtenido

| Elemento | Valor obtenido |
|----------|----------------|
| Código HTTP | 200 OK |

La prueba falló, ya que el sistema permitió generar una recomendación sin autenticación.

### Estado 
Fallido
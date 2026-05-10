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


### Información adicional
Se consideran ambas pruebas exitosas ya que el primero nos mostró que el sistema está funcionando según lo requerido, mientras que el segundo
nos señaló un problema importante a corregir en el sistema.

**Tiempo de desarrollo**: 4 horas





# Pruebas Unitarias – HU5

## Historia de Usuario

### HU5
**Descripción:**  
Como cliente que busca tomar un préstamo quiero una simulación recomendada para saber qué monto es más probable que me aprueben.

### Criterios de aceptación
- Dado que el cliente ingresa sus datos para simular un préstamo, cuando solicita una recomendación, entonces el sistema muestra un monto sugerido con mayor probabilidad de aprobación.
- Dado que el sistema genera una simulación recomendada, cuando el cliente revisa el resultado, entonces puede identificar fácilmente el monto, cuota y plazos recomendados.

### Post-it relacionados
- P-34



# Endpoint probado

`POST /api/recommendation`

# Caso de prueba 1

## Nombre
`test_hu5_recommendation_normal`

## Objetivo
Verificar que un usuario autenticado pueda obtener una simulación recomendada correctamente.

## Contexto de ejecución
Para ejecutar esta prueba es necesario que los microservicios `auth` y `simulacion` estén levantados.  
En `setUpClass()` se registra un usuario de prueba, se realiza login y se obtiene un token JWT válido.

## Datos de entrada

| Parámetro | Valor |
|---|---|
| Authorization | Bearer `<token válido>` |
| ingreso | 1000000 |

## Resultado esperado

| Elemento | Valor esperado |
|---|---|
| Código HTTP | 200 OK |
| cuota | 300000 |
| monto | 7200000 |
| plazo | 24 |

## Resultado obtenido

| Elemento | Valor obtenido |
|---|---|
| Código HTTP | 200 OK |
| cuota | 300000 |
| monto | 7200000 |
| plazo | 24 |

La prueba fue exitosa y el endpoint retornó los valores esperados.

## Estado
Aprobado

---

# Caso de prueba 2

## Nombre
`test_hu5_recommendation_lower_income`

## Objetivo
Verificar que el sistema ajuste correctamente la simulación recomendada cuando el usuario ingresa un menor nivel de ingreso.

## Contexto de ejecución
Para ejecutar esta prueba es necesario que los microservicios `auth` y `simulacion` estén levantados.  
En `setUpClass()` se registra un usuario de prueba, se realiza login y se obtiene un token JWT válido.

## Datos de entrada

| Parámetro | Valor |
|---|---|
| Authorization | Bearer `<token válido>` |
| ingreso | 500000 |

## Resultado esperado

| Elemento | Valor esperado |
|---|---|
| Código HTTP | 200 OK |
| cuota | 150000 |
| monto | 3600000 |
| plazo | 24 |

## Resultado obtenido

| Elemento | Valor obtenido |
|---|---|
| Código HTTP | 200 OK |
| cuota | 150000 |
| monto | 3600000 |
| plazo | 24 |

La prueba fue exitosa y el endpoint ajustó correctamente los valores de la recomendación.

## Estado
Aprobado

---

# Resultado de ejecución

Las pruebas fueron ejecutadas utilizando el framework `unittest` de Python.

Resultado obtenido:

```text
Ran 2 tests in 0.358s

OK
```

### Información adicional
Se consideran ambas pruebas exitosas, con ambos resultados de testing *aprobados*.

**Tiempo de desarrollo**: 3 horas

# Screenshots de las pruebas
<img width="1294" height="404" alt="Screenshot_test_recommendation" src="https://github.com/user-attachments/assets/0e5cf253-4fbe-4b26-b252-19f3e90a4ebd" />
Resultado Testing HU1


<img width="1640" height="168" alt="Screenshot_test_recommendationHU5" src="https://github.com/user-attachments/assets/bd07c6b8-c984-4834-bd07-a914315e0d15" />
Resultado Testing HU5

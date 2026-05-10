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
* Microservicio auth en ejecución.
* Microservicio simulacion en ejecución.
* Usuario registrado previamente.
* Token JWT válido.
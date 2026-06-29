#ENDPOINT SELECCIONADO

Se seleccionó el 'endpoint: POST http://localhost:3002/api/simular'. Este endpoint corresponde a la simulación de un crédito, ingresando monto, plazo e ingresos. Al ser uno de los pilares del sistema y una parte importante de la experiencia de usuario se considera buen candidato para realizar las pruebas.

El endpoint puede funcionar con o sin autenticación por token, pero sí es de carácter obligatorio un body json de formato:

{ "monto": 1000000, "plazo": 12, "ingresos": 1500000 }


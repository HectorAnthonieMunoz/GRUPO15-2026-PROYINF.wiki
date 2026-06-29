## 1. Endpoint Seleccionado

Se seleccionó el endpoint: `POST http://localhost:8080/simulacion/api/recommendation`. Este endpoint corresponde a la simulación de un crédito, ingresando los ingresos. Al ser uno de los pilares del sistema y una parte importante de la experiencia de usuario se considera buen candidato para realizar las pruebas.

## 2. Endpoint bajo prueba

| Elemento | Valor |
|---|---|
| Protocolo | HTTP |
| Host | localhost |
| Puerto | 8080 |
| Endpoint | `/simulacion/api/recommendation` |
| Método HTTP | POST |
| Content-Type | application/json |
| Cuerpo de la solicitud | `{ "ingreso": 1000000 }` |

## 3. Plan de pruebas

Se diseñaron tres pruebas. De estos, se ejecutó el escenario P1.

| Prueba | Tipo de prueba | Usuarios simulados | Ramp-up | Iteraciones por usuario | Total de solicitudes esperadas | Criterio esperado |
|---|---:|---:|---:|---:|---:|---|
| P1 | Load Test | 4000 | 30 segundos | 5 | 20000 | Tiempo de respuesta <= 1000 ms |
| P2 | Spike Test | 250 | 10 segundos | 1 | 250 | Tiempo de respuesta <= 2000 ms |
| P3 | Stress Test | 500 | 60 segundos | 2 | 1000 | Tiempo de respuesta <= 3000 ms |

El escenario P1 fue seleccionado para ejecución porque representa la carga más exigente del plan configurado, con 4000 usuarios simulados y 20000 solicitudes totales al endpoint. Se seleccionaron estos valores ya que cercano a los 4000 usuarios se encontró el error.

## 4. Archivos generados

Los archivos asociados a la prueba se versionan en la carpeta `loadtests/` del repositorio:

```text
loadtests/
├── ApacheJMeter.jmx
├── loadtest_results.jtl
├── response_time.png
└── loadtest_summary.csv
```

## 5. Resultados de la prueba ejecutada: P1 Load Test

Esta prueba generó 20000 solicitudes durante aproximadamente 33,465 segundos.

| Métrica | Resultado |
|---|---:|
| Solicitudes totales | 20000 |
| Solicitudes exitosas | 17977 |
| Solicitudes fallidas | 2023 |
| Tasa de error | 10,12 % |
| Duración aproximada de la ejecución | 33,465 segundos |
| Throughput aproximado | 559,82 req/s |
| Tiempo promedio de respuesta | 256,19 ms |
| Mediana | 30 ms |
| Percentil 90 | 1021 ms |
| Percentil 95 | 1846,05 ms |
| Percentil 99 | 2166 ms |
| Tiempo mínimo | 1 ms |
| Tiempo máximo | 2261 ms |

De las 2023 solicitudes fallidas, 2021 corresponden a solicitudes que recibieron respuesta HTTP 200, pero no cumplieron con la condición de tiempo de respuesta de 1000 ms. Las otras 2 solicitudes fallaron por `java.net.BindException`, por lo que es un problema de conexión o disponibilidad de sockets.

## 6. Gráfico de response time

El siguiente gráfico muestra el tiempo de respuesta de las solicitudes ejecutadas durante la prueba P1. La línea horizontal representa el umbral esperado de 1000 ms.

<img width="1920" height="500" alt="response-time" src="https://github.com/user-attachments/assets/ff96ce59-8599-4959-979f-95865e48f9ba" />

A partir del gráfico se observa que durante los primeros segundos la mayoría de las respuestas se mantuvo bajo el límite esperado. Sin embargo, a medida que aumentó la concurrencia, aparecieron bloques de solicitudes con tiempos superiores a 1000 ms, alcanzando valores máximos cercanos a 2261 ms.

## 7. Análisis del resultado

El resultado muestra que el endpoint es capaz de responder correctamente a una alta cantidad de solicitudes, ya que 19998 solicitudes recibieron código HTTP 200. A pesar de esto, bajo una carga de 4000 usuarios simulados y 20000 solicitudes totales, el sistema presenta degradación de rendimiento en una parte de las respuestas.

Esto sugiere que el sistema responde bien en condiciones normales o moderadas, pero acumula latencia cuando aumentan los usuarios. Una causa probable es la saturación de recursos del servidor local, del pool de conexiones o de los hilos disponibles para procesar solicitudes.

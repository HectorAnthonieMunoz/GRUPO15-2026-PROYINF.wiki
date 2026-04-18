## 3- Estimación de Esfuerzo (Planning Poker)

### Escala de Story Points
Se ha establecido una escala de puntos basada en la secuencia de Fibonacci, limitada al rango (**1 a 8**):
* **1-2:** Tareas simples (formularios básicos, textos estáticos).
* **3-5:** Complejidad media (lógica de negocio, integración de APIs).
* **8:** Complejidad alta (algoritmos complejos, optimización de datos).

### Tabla de Estimaciones
| ID | Título de la Historia de Usuario | Story Points | Justificación |
| :--- | :--- | :---: | :--- |
| **HU 1** | Simulaciones personalizadas | **5** | Requiere lógica de cálculo financiero dinámico según datos del usuario. |
| **HU 2** | Subida de documentos digital | **3** | Implementación de carga de archivos y manejo de almacenamiento. |
| **HU 3** | Carga manual de antecedentes | **2** | Desarrollo de formularios estándar para persistencia de datos. |
| **HU 4** | Información de probabilidades | **5** | Implementación del algoritmo que determina el riesgo del préstamo. |
| **HU 5** | Simulación recomendada | **8** | Alta complejidad técnica por el motor de optimización de montos sugeridos. |

> **Nota:** La HU con mayor puntaje (HU 5) ha sido priorizada para su desarrollo inmediato debido a su alto impacto en el valor del negocio.

## Descomposición HU 5
Para poder implementar la HU 5, se va a descomponer en las siguientes tareas:
* Dentro de simulación se va a generar el controlador de recomendación
* En las rutas se va a generar la de recomendación
* En Index se actualizara la ruta
* Implementar dentro del front end un botón que actualice la simulación con la recomendación

## Trabajo realizado
Se realizaron los primeros 3 puntos anteriormente descritos, mas debido a un error con el microservicio de simulación, no se ha podido avanzar mas allá por el momento, el tiempo empleado para el avance de esta HU es de alrededor de 5 horas, sobre todo debido al error que se está presentando
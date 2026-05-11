# HU 1: Estimación de Probabilidad de Aprobación Personalizada
Descripción: Como usuario, quiero conocer mi probabilidad real de aprobación basada en mis ingresos y deudas, para poder ajustar los parámetros del crédito y maximizar mis opciones antes de solicitarlo oficialemente.

### 📝 Descomposición de Tareas
🔹 Tarea 1: Diseño de lógica de negocio (Scoring): Definición de umbrales de carga financiera (DTI) para determinar niveles de probabilidad (Alta, Media, Baja).  

🔹 Tarea 2: Actualización del Esquema de Base de Datos: Creación de migración para persistir los campos probabilidad, nivel y carga_financiera en la tabla simulaciones.  

🔹 Tarea 3: Implementación de lógica en Microservicio de Simulación: Modificación del controlador para procesar ingresos y deudas en el cálculo del endpoint POST /simular.  

🔹 Tarea 4: Interfaz de entrada de datos: Integración de campos financieros en el componente SimulacionForm en el frontend.  

🔹 Tarea 5: Visualización de resultados (Feedback Visual): Implementación de indicadores dinámicos por colores (semáforo) en la Vista Previa.  

🔹 Tarea 6: Persistencia en Historial y Detalle: Ajuste de las vistas de historial y detalle para recuperar y mostrar los resultados de evaluación guardados.  

### ⏱️ Registro de Trabajo

Tiempo estimado: *8 horas*.  


Tiempo real empleado: *10 horas*.  


Justificación de la HU: Se priorizó esta HU por ser el núcleo de la propuesta de valor del simulador, reduciendo la incertidumbre del usuario antes de pasar a la etapa de solicitud.  

Estado: *Finalizado* ✅
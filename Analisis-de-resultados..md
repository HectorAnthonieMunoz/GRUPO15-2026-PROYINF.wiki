# Iteración de Historias de Usuario

## Análisis de resultados de pruebas

Durante el Hito 3 se ejecutaron pruebas unitarias sobre el endpoint `POST /api/recommendation`, asociado a las historias de usuario HU1 y HU5.

Los resultados obtenidos permitieron comprobar que la funcionalidad principal del endpoint opera correctamente. Las pruebas `test_recommendation_success`, `test_hu5_recommendation_normal` y `test_hu5_recommendation_lower_income` finalizaron exitosamente, retornando los valores esperados de monto recomendado, cuota y plazo para distintos niveles de ingreso.

Sin embargo, la prueba `test_recommendation_without_token` evidenció un defecto en el sistema. En este caso se esperaba una respuesta HTTP 401 (Unauthorized) al no enviar un token de autenticación, pero el endpoint respondió HTTP 200 (OK), generando igualmente una recomendación.

Este resultado demuestra que actualmente el endpoint permite el acceso sin autenticación, lo que representa un riesgo de seguridad y un problema de control de acceso para la plataforma.

---

## Revisión de HU1

### Estado

**Modificar**

### Justificación

Las pruebas funcionales demostraron que el cálculo de recomendaciones opera correctamente. Sin embargo, también evidenciaron que el endpoint asociado permite solicitudes sin autenticación.

Por este motivo, se modifica la historia de usuario para incorporar explícitamente el requisito de autenticación previa antes de acceder a recomendaciones personalizadas.

### Cambio incorporado

Se agrega el siguiente criterio de aceptación:

> Dado que el cliente desea obtener una recomendación personalizada, cuando solicita una recomendación, entonces debe encontrarse autenticado en el sistema.

---

## Revisión de HU5

### Estado

**Modificar**

### Justificación

Las pruebas ejecutadas validaron que el sistema genera correctamente recomendaciones para distintos niveles de ingreso. No obstante, el defecto detectado en el control de acceso también afecta esta historia de usuario.

Para asegurar la protección de la funcionalidad y mantener la consistencia con los requisitos de seguridad del sistema, se incorpora la exigencia de autenticación antes de acceder a la recomendación.

### Cambio incorporado

Se agrega el siguiente criterio de aceptación:

> Dado que el cliente desea obtener una simulación recomendada, cuando solicita una recomendación, entonces debe encontrarse autenticado en el sistema.

---

## Conclusión

Las pruebas ejecutadas durante el Hito 3 permitieron validar la funcionalidad principal de generación de recomendaciones y, al mismo tiempo, detectar un problema relacionado con la autenticación de usuarios.

Como resultado, las historias de usuario HU1 y HU5 fueron modificadas para incorporar explícitamente requisitos de autenticación, mejorando la seguridad y el control de acceso de la plataforma.
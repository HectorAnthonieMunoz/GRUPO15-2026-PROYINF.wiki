## Re-estimación de Historias de Usuario – Hito 5

Para este hito revisamos las estimaciones que hicimos en el Hito 2. La idea fue compararlas con lo que realmente pasó durante el desarrollo, considerando las pruebas, los problemas de integración y los cambios que hubo que hacer en algunas HUs.

Mantuvimos la escala Fibonacci porque nos sirvió para comparar la dificultad entre historias. 
| HU | Estado | Estimación Hito 2 | Re-estimación Hito 5 | Cambio | Justificación |
|---|---|---:|---:|---|---|
| HU1 - Simulaciones personalizadas | Implementada | 5 SP | 8 SP | Sube | Al principio parecía solo una simulación, pero después hubo que considerar validaciones, pruebas y problemas como el acceso sin autenticación. Por eso terminó siendo más compleja. |
| HU2 - Subida de documentos digital | No implementada | 3 SP | 5 SP | Sube | Se pensó como algo simple, pero en realidad implica validar archivos, guardarlos, asociarlos a una solicitud y manejar errores. |
| HU3 - Carga manual de antecedentes | No implementada | 2 SP | 3 SP | Sube | Sigue siendo una HU simple, pero requiere validaciones y conexión con el flujo de solicitud, por eso aumenta un poco. |
| HU4 - Información de probabilidades | Parcial / no implementada completamente | 5 SP | 5 SP | Se mantiene | La dificultad sigue siendo media. Parte de la lógica se relaciona con la simulación, por lo que no se considera necesario subirla. |
| HU5 - Simulación recomendada | Implementada / iterada | 8 SP | 8 SP | Se mantiene | Desde el inicio se consideró compleja, y eso se confirmó durante el desarrollo. Involucra cálculo, recomendación y relación con los datos ingresados por el usuario. |

### Análisis

Al revisar las estimaciones, nos dimos cuenta de que algunas HUs estaban subestimadas. En el Hito 2 nos enfocamos más en lo que el usuario veía, pero después aparecieron detalles técnicos que también toman tiempo, como autenticación, validaciones, integración entre servicios y pruebas.

La HU1 fue una de las que más cambió, porque no era solo hacer la simulación, sino también asegurar que el endpoint funcionara correctamente y no permitiera usos incorrectos. Por eso pasó de 5 a 8 SP.

La HU5 se mantiene en 8 SP, porque desde el inicio se veía como una de las más grandes. Con el desarrollo se confirmó que era una HU compleja, pero no más de lo que habíamos estimado.

Las HU2 y HU3 no se implementaron, pero al revisarlas con más experiencia creemos que estaban un poco bajas. No eran solo pantallas o formularios, también necesitaban validaciones, persistencia y manejo de errores.


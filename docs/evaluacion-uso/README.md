# Prueba informal de uso y mejora de los estados

## Registro de los comentarios recibidos

Registro del 2 de diciembre de 2026, a partir del relato del responsable del proyecto. El responsable indica que diez personas probaron la beta en su laptop, en la universidad. Esa laptop es el segundo equipo donde se realizó la instalación asistida.

Según ese relato, las personas consideraron que el programa estaba bien y no comunicaron problemas de funcionamiento. Entre los comentarios se señaló que los colores de los estados de los lockers se percibían apagados y costaba distinguirlos. No se conoce cuántas personas formularon específicamente esa observación, por lo que no se asigna una frecuencia.

La actividad se documenta como una **prueba informal con diez participantes anónimos y comentarios verbales**. No se aplicó un cuestionario estructurado ni se tomaron notas individuales sistemáticas. No se registraron tiempos, puntuaciones, porcentajes de satisfacción ni resultados de tareas por participante. No se reconstruyen esos datos retrospectivamente ni se afirma que no existan defectos.

Para preservar el anonimato, los participantes pueden identificarse en el informe como U01 a U10, sin relacionarlos con los usuarios que crearon. La lista privada de cuentas proporcionada por el responsable no se copia al repositorio, a las capturas ni a este registro. No se afirma que cada participante haya ejecutado todos los flujos.

El relato anterior de dos personas sin incidencias no se suma a los diez como si fueran doce participantes diferentes: no se confirmó si los grupos se superponen. El recorrido realizado por el asistente tampoco cuenta como un participante humano adicional.

## Mejora aplicada

Se mantiene la asociación de estado y color indicada en la observación:

| Estado | Color de etiqueta | Fondo del locker |
| --- | --- | --- |
| Disponible | Verde #15803d | Verde claro #dcfce7 |
| Ocupado | Gris #4b5563 | Gris claro #e5e7eb |
| Fuera de servicio | Naranja #c2410c | Naranja claro #ffedd5 |

Cada locker muestra una franja lateral de color y una etiqueta sólida con el nombre del estado en blanco. El resumen superior utiliza los mismos colores y fondos. Las palabras Disponible, Ocupado y Fuera de servicio permanecen visibles para no depender solo del color. La mejora afecta únicamente la presentación del inventario; no modifica reglas de préstamo, estados almacenados ni permisos.

## Comprobación técnica de la mejora

Se ejecutó la aplicación en una copia aislada con SQL Server LocalDB y datos ficticios: doce lockers, uno ocupado por DEMO-1002 y otro fuera de servicio. Se revisó la pantalla en escritorio y con un viewport móvil de 390 por 844 px. En móvil, el ancho del documento y el de la pantalla fueron ambos de 390 px, sin desbordamiento horizontal de la página.

Los estilos calculados por el navegador muestran texto blanco sobre #15803d, #4b5563 y #c2410c. El contraste calculado entre el texto y esos fondos es 5,02:1, 7,56:1 y 5,18:1, respectivamente. Esta comprobación de colores no constituye una auditoría completa de accesibilidad.

Se ejecutó la suite existente con LOCKERS_TEST_SQL configurada: **cinco pruebas aprobadas, cero fallidas y cero omitidas**. El TRX se conserva localmente en TestResults/contraste-estados.trx, excluido de Git. No se añadieron pruebas que simplemente reproduzcan valores de CSS.

Capturas auténticas de la aplicación con datos ficticios, guardadas sin retoques:

- [Inventario en escritorio](capturas/estados-escritorio.jpg).
- [Inventario en móvil](capturas/estados-movil.jpg).

La mejora está verificada técnicamente. Posteriormente, el responsable comunicó que la participante que había señalado la dificultad confirmó verbalmente que los nuevos colores permitían distinguir de inmediato Disponible, Ocupado y Fuera de servicio, sin necesitar leer las etiquetas. Esta confirmación corresponde a una participante anónima; no se extiende a las otras nueve personas ni se presenta como una encuesta. Las etiquetas de texto se conservan como apoyo adicional.

## Instalación en el segundo equipo

Las capturas remitidas por el responsable el 2 de diciembre muestran disponibilidad del SDK .NET 10.0.404 y LocalDB, restauración y compilación correctas, aplicación de la migración 20261116224457_Inicial e inicialización de datos ficticios. También muestran acceso administrativo, acceso como biblioteca.demo, entrega del locker 02 a DEMO-1002, cierre y nuevo arranque de la aplicación, conservación del préstamo después del reinicio y devolución con cero asignaciones activas.

Con esas evidencias aportadas por el usuario se considera comprobada la instalación y el recorrido funcional en el segundo equipo. El asistente no controló directamente esa laptop. La salida del SHA exacto no quedó visible en las capturas recibidas y no se le atribuye una revisión exacta no documentada. Tampoco se afirma que las cinco pruebas automatizadas se hayan ejecutado en esa laptop: su ejecución está comprobada en la computadora de desarrollo.

## Texto sugerido para el informe

Se realizó una prueba informal de uso con diez participantes anónimos en una laptop dentro de la universidad. La retroalimentación se obtuvo verbalmente y, según el responsable de la actividad, no se comunicaron fallos de funcionamiento. Se identificó una oportunidad de mejora en la diferenciación visual de los estados de los lockers. Como respuesta, se reforzaron los colores verde, gris y naranja mediante fondos, franjas y etiquetas de texto. No se aplicó una encuesta estructurada ni se registraron métricas individuales; por tanto, los resultados describen observaciones cualitativas y no una medición formal de satisfacción.

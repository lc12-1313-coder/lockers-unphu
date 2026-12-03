# Cierre de la entrega v0.1.0-beta

## Alcance de la beta

Entrega académica del sistema web de gestión de lockers de la Biblioteca UNPHU. Incluye inicio y cierre de sesión, cambio de contraseña, tres roles, registro y búsqueda de estudiantes, inventario y mantenimiento de lockers, entrega y devolución de llaves, consulta del préstamo propio, reportes y administración de cuentas del equipo.

La presentación de Disponible, Ocupado y Fuera de servicio conserva etiquetas de texto y diferencia los estados mediante verde, gris y naranja con fondos y franjas visibles.

## Comprobación final

Se realizó el 2 de diciembre de 2026, con finalización a las 21:11:24 UTC−04:00, en una copia de trabajo limpia creada desde main en 56fe6cef4b23a9271aa9fc085d9ca14a2e6f3355. La incorporación de cierre solo modifica documentación; no cambia src, tests, configuración ni dependencias. El tag identifica la revisión integrada que contiene ese mismo código y este registro.

Entorno de comprobación: Windows, SDK .NET 10.0.404, EF Core/Identity 10.0.15 y SQL Server LocalDB. Se configuró LOCKERS_TEST_SQL con autenticación integrada para que se ejecutaran las cuatro pruebas SQL, además de la prueba HTTP.

| Comprobación | Resultado observado |
| --- | --- |
| dotnet restore | Dependencias restauradas correctamente. |
| dotnet tool restore | dotnet-ef 10.0.15 restaurado. |
| dotnet build --no-restore | Compilación satisfactoria, cero errores y cero advertencias. |
| dotnet test --no-build | Cinco aprobadas, cero fallidas, cero omitidas. |
| EF Core has-pending-model-changes | Sin cambios pendientes respecto a la migración. |

Comandos de la comprobación, desde la raíz y con el SDK correcto disponible:

```powershell
dotnet restore
dotnet tool restore
dotnet build --no-restore
$env:LOCKERS_TEST_SQL = 'Server=(localdb)\MSSQLLocalDB;Integrated Security=True;TrustServerCertificate=True'
dotnet test --no-build --logger 'trx;LogFileName=cierre-beta.trx'
dotnet ef migrations has-pending-model-changes --no-build --project src/LockersUnphu -- --environment Development
```

Salida final de la suite: **Failed: 0, Passed: 5, Skipped: 0, Total: 5**. El archivo cierre-beta.trx queda en tests/LockersUnphu.Tests/TestResults dentro de la copia local de comprobación; está excluido de Git. Las pruebas SQL crean y eliminan bases temporales. No se alteraron las bases de uso del responsable.

Las cinco pruebas y sus múltiples escenarios comprueban acceso y antifalsificación; migración, seed, Identity e índices; estudiantes, inventario y privacidad; entrega, devolución, concurrencia, reportes y persistencia; administración del equipo y revocación de sesiones.

## Evidencias funcionales y de uso

- PF-002 conserva el rechazo real de un segundo préstamo sobre un locker ocupado, mediante capturas y consultas SQL antes y después del intento.
- El responsable aportó evidencia de instalación y recorrido funcional en una segunda laptop: compilación, migración, inicio de sesión, entrega, cierre y nuevo arranque, conservación del préstamo y devolución. No se atribuye a esa laptop la ejecución de la suite automatizada ni un SHA que no se recibió en las capturas.
- Según el relato del responsable, diez personas probaron la aplicación en la universidad y no comunicaron fallos de funcionamiento. La actividad fue informal y los comentarios fueron verbales. Se registró y atendió la observación sobre colores poco distinguibles.
- La participante que señaló esa observación confirmó verbalmente al responsable que podía distinguir inmediatamente los tres estados con la nueva presentación. La confirmación se atribuye únicamente a esa participante anónima.
- El recorrido posterior del asistente se distingue de los participantes humanos y no se contabiliza como una persona adicional.

No se identificaron incidencias funcionales abiertas durante las comprobaciones descritas. Eso no certifica ausencia de todo defecto. No se inventan métricas de satisfacción, tiempos ni cuestionarios.

## Identificación de la entrega

La etiqueta anotada v0.1.0-beta se publica sobre el commit de main que integra este cierre. Para consultar su SHA exacto y comprobar el código descargado:

```text
git rev-parse "v0.1.0-beta^{commit}"
git show --no-patch v0.1.0-beta
```

El tag identifica la entrega; no instala el programa ni publica un servidor web. La publicación de GitHub proporciona las fuentes de esa versión y notas de entrega. Los datos, las contraseñas de demostración elegidas localmente y las bases SQL no se incluyen en los archivos de descarga.

## Límites y trabajo posterior

La beta requiere .NET y SQL Server y se ejecuta localmente según el README. No hay despliegue web público del programa. El manual completo con capturas y un despliegue accesible por internet son ampliaciones posteriores. La evaluación de uso documentada es cualitativa e informal, no una medición estructurada de usabilidad. El informe académico final se actualiza por el responsable del proyecto.

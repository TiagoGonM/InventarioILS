# InventarioILS
Control de stock de inventario hecho con .NET 9.0 y WPF.

**Posibles mejoras**
- Adaptar arquitectura a `MVVM` (parece ser la más adecuada en WPF. Requeriría reescribir parte del código) y uso de *bindings* en la mayoria del código.
- Copias de seguridad de la base de datos en línea.
- Migración a una base de datos más robusta como `PostgreSQL` (como alternativa local, podria utilizarse una existente o crearse una imagen de Docker de Postgre).
- Reestructurar la base de datos para una mayor escalabilidad y menor complejidad.
- Migración a una tecnología .NET mas actual como `MAUI` o `AvaloniaUI` (requeriría reescribir parte del código).
- Creación de un sistema de registro de la aplicación o "logger" (por ejemplo desarrollando un sistema que utilice y dependa de `Microsoft.Extensions.Logging`).

## DISCLAIMER DE LICENCIA Y RESPONSABILIDADES
- El proyecto se encuentra abierto a contribuciones o forks del mismo para su modificación y distribución, tal como la licencia lo indica.
- Los desarrolladores formales del proyecto ([TiagoGonM](https://github.com/TiagoGonM) y [FaustiBar](https://github.com/FaustiBar)) **no** han planificado, y tampoco tomarán presencia en el desarrollo e implementación de futuras versiones correctivas, perfectivas o adaptativas hasta que se indique lo contrario en potenciales y/o posibles futuras adiciones de características.
- Los desarrolladores formales del proyecto toman la responsabilidad de realizar las observaciones necesarias e aceptar o rechazar futuras contribuciones al [repositorio principal y auténtico del proyecto](https://github.com/TiagoGonM/InventarioILS).

Más información: [MIT License](https://github.com/TiagoGonM/InventarioILS/blob/main/LICENSE)

## Vista principal del programa
<img width="1600" height="940" alt="image" src="https://github.com/user-attachments/assets/933c05dd-d926-4f9f-b25a-39153ca540dd" />


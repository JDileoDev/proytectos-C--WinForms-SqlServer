#  Sistema de Gestión de Préstamos por Sucursal

Esta es una aplicación de escritorio desarrollada en **C# (WinForms)** diseñada para centralizar la gestión de créditos financieros distribuidos por sucursales. El sistema permite administrar la entrega de préstamos, el registro de clientes y el seguimiento por ubicación geográfica.

##  Paradigma y Tecnologías

* **Paradigma:** Programación Orientada a Eventos y Programación por Capas.
* **Lenguaje:** C# (.NET).
* **Base de Datos:** Microsoft SQL Server.
* **Arquitectura:** Modelo de datos relacional para la integridad entre Sucursales, Clientes y Préstamos.

##  Funcionalidades Principales

* **Gestión Multisucursal:** Registro y administración de diferentes sedes operativas.
* **Control de Préstamos:** Lógica para la asignación de montos, plazos y estados de crédito.
* **Administración de Clientes:** Base de datos centralizada de beneficiarios.
* **Reportes:** Visualización de la actividad financiera por cada sucursal mediante eventos de consulta.

##  Configuración e Instalación

### Requisitos previos
* Visual Studio (2019/2022).
* Instancia de SQL Server (Express/LocalDB).
* .NET Framework/Core correspondiente.

### Pasos para Ejecución
1. **Clonar el repositorio:**
   ```bash
   git clone [https://github.com/JDileoDev/proyectos-CSharp-WinForms-SqlServer.git](https://github.com/JDileoDev/proyectos-CSharp-WinForms-SqlServer.git)
Base de Datos:

Localizar el script SQL en la carpeta /database (próximamente).
Cambiar la ruta de conexion por la de tu base de datos

Ejecutarlo en SQL Server Management Studio para crear el esquema de tablas y relaciones.

Ejecución:

Abrir la solución .sln dentro de la carpeta Sistema de prestamos por Sucursal.

Iniciar el proyecto (F5).

 Roadmap DevOps (Enfoque en Datos)
[ ] Backup Automático: Crear un script de Bash/PowerShell para automatizar los respaldos de la base de datos de préstamos.

[ ] Dockerización: Configurar un entorno de base de datos SQL Server preconfigurado con datos de prueba para desarrolladores.

[ ] Seguridad: Implementar encriptación básica para datos sensibles en la base de datos.

Javier Dileo - GitHub Profile

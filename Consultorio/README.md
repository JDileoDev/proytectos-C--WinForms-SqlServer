#  Sistema de Gestión de Consultorio

Este proyecto es una aplicación de escritorio desarrollada en **C# (WinForms)** orientada a la gestión de un consultorio médico. El sistema utiliza **SQL Server** para la persistencia de datos y se basa en un paradigma de desarrollo robusto.

##  Paradigma y Tecnologías

* **Paradigma:** Programación Orientada a Eventos (manejo de interactividad mediante controles de usuario y disparadores).
* **Lenguaje:** C#
* **Framework:** .NET (Windows Forms)
* **Base de Datos:** Microsoft SQL Server
* **Arquitectura:** Separación de lógica de acceso a datos e interfaz de usuario.

##  Funcionalidades del Sistema

La aplicación gestiona la interacción del usuario a través de eventos para:
* Registro y consulta de pacientes.
* Gestión de turnos médicos en tiempo real.
* Validación de entradas de usuario y manejo de excepciones.

##  Configuración e Instalación

### Requisitos previos
* Visual Studio (2019 o superior) con soporte para .NET Desktop.
* Instancia de SQL Server activa.

### Pasos para Ejecución
1. **Clonar el repositorio:**
   ```bash
   git clone [https://github.com/JDileoDev/proyectos-CSharp-WinForms-SqlServer.git](https://github.com/JDileoDev/proyectos-CSharp-WinForms-SqlServer.git)
Configuración de Base de Datos:

Importar el esquema de tablas en SQL Server.

Ajustar la cadena de conexión en el código para apuntar a tu servidor local.

Ejecución:

Abrir la solución .sln y ejecutar el proyecto desde el IDE.

Roadmap DevOps (Próximos pasos)
[ ] Dockerización de DB: Desplegar SQL Server en un contenedor para evitar instalaciones locales pesadas.

[ ] Scripting: Automatizar la carga de datos iniciales mediante scripts de SQL/PowerShell.

[ ] Documentación: Generar diagramas de flujo para los eventos principales del sistema.

Desarrollado por Javier Dileo - Estudiante Tecnico Superior en Redes y Ciberseguridad.

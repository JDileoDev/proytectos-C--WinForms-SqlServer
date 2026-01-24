#  Sistema de Gestión de Sedes y Cursos

Este proyecto es una aplicación de escritorio desarrollada en **C# (WinForms)** diseñada para administrar la oferta académica de una institución. Permite la gestión de sedes físicas y la asignación de cursos asociados a cada una.

##  Paradigma y Tecnologías

* **Paradigma:** Programación Orientada a Eventos.
* **Lenguaje:** C# (.NET)
* **Interfaz:** Windows Forms (WinForms).
* **Base de Datos:** Microsoft SQL Server.
* **Lógica:** Implementación de relaciones uno a muchos (Sedes -> Cursos).

##  Características Técnicas

La aplicación utiliza manejadores de eventos para gestionar la lógica de usuario:
* **Gestión de Sedes:** Registro, edición y visualización de ubicaciones.
* **Control de Cursos:** Administración de la oferta educativa vinculada a sedes específicas.
* **Capa de Datos:** Conexión mediante ADO.NET para la comunicación con SQL Server.

##  Configuración e Instalación

### Requisitos previos
* Visual Studio (2019/2022).
* SQL Server Express o LocalDB.
* SDK de .NET adecuado para el proyecto.

### Pasos para Ejecución
1. **Clonar el repositorio:**
   ```bash
   git clone [https://github.com/JDileoDev/proyectos-CSharp-WinForms-SqlServer.git](https://github.com/JDileoDev/proyectos-CSharp-WinForms-SqlServer.git)
Preparar la DB:

Crear una base de datos en SQL Server.

Ajustar la cadena de conexion con tu base de datos

Ejecución:

Abrir el archivo de solución dentro de la carpeta Sedes y Cursos.

Compilar y ejecutar (F5).

 Roadmap DevOps
[ ] Infraestructura como Código: Crear scripts de migración SQL para versionar los cambios en la base de datos.

[ ] Contenedores: Crear un archivo docker-compose.yml para levantar la instancia de SQL Server de forma efímera para pruebas.

[ ] Validación: Implementar pruebas unitarias para la lógica de asignación de cursos.

Javier Dileo - Estudiante de Tecnico Superior en Redes y Ciberseguridad

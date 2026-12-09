# ⚙️ Manual Técnico y de Despliegue — NEXUS (v1.0.0)

## 1. Arquitectura y Stack Tecnológico
**NEXUS** es una aplicación de escritorio desarrollada bajo el paradigma de Programación Orientada a Objetos (POO) y organizada en capas lógicas dentro del ecosistema .NET:
* **Lenguaje y Framework:** C# 12 sobre **.NET 8.0 (`net8.0-windows`)**.
* **Capa de Presentación (UI):** Windows Forms (`NexusForms`) con recursos gráficos y sonoros gestionados en la carpeta `Assets`.
* **Motor de Base de Datos:** Microsoft SQL Server (`NEXUS_DB`) conectado mediante `Microsoft.Data.SqlClient` / `System.Data.SqlClient`.
* **Librerías Especializadas:**
  * `OpenCvSharp4` y `OpenCvSharp4.runtime.win`: Procesamiento de imagen y visión por computadora.
  * `System.Speech`: Síntesis de voz narrativa y retroalimentación auditiva en tiempo real.
* **Empaquetado y Distribución:** Instalador ClickOnce (`NexusForms.application` y `setup.exe` generados en `app.publish`).

---

## 2. Estructura del Proyecto y Clases Principales
La solución (`NexusForms.sln`) separa las responsabilidades del sistema en los siguientes componentes:
* **Punto de Entrada (`Program.cs` / `Launcher.exe`):** Configura el entorno visual de Windows Forms, inicializa los servicios principales y lanza el formulario de inicio.
* **Capa de Presentación (`Forms/`):**
  * Formularios interactivos para el menú principal, creación/selección de comandante y nave, interfaz de exploración táctica, inventario y bitácora de misiones.
  * Validación de entradas de usuario en interfaz y manejo de eventos asíncronos/multimedia.
* **Capa de Modelo / Dominio (`Models/`):**
  * `Jugador`: Encapsula los datos del perfil del usuario, progreso y atributos.
  * `Nave`: Modela las características técnicas de la nave seleccionada (integridad, energía, capacidad).
  * `Partida`: Representa la sesión activa asociando jugador, nave, sector actual y marca temporal de guardado.
  * `InventarioItem` y `EstadoMision`: Gestionan los objetos recolectados y el estado de cumplimiento de cada objetivo.
* **Capa de Acceso a Datos (`Data/`):**
  * Centraliza la conexión a SQL Server leyendo la cadena de conexión desde el archivo de configuración local (`App.config` / `NexusForms.dll.config`).
  * Implementa operaciones **CRUD completas** utilizando **consultas SQL parametrizadas** (`SqlCommand` con `Parameters.AddWithValue`) para prevenir inyección SQL.
  * Protege todas las transacciones contra fallos de red o disponibilidad del servidor mediante bloques estructurados `try-catch`.

---

## 3. Diseño de la Base de Datos (`NEXUS_DB`)
El esquema relacional completo se encuentra en el script **`01_NEXUS_DB_Completa.sql`** y está compuesto por 5 tablas normalizadas con integridad referencial:
1. **`Jugadores`:** Registro de perfiles de usuario (`IdJugador` PK, nombre, estadísticas).
2. **`Naves`:** Catálogo y estado de las naves (`IdNave` PK, nombre, atributos base).
3. **`Partidas`:** Tabla maestra de sesiones guardadas (`IdPartida` PK, `IdJugador` FK, `IdNave` FK, ubicación/estado, fecha de guardado).
4. **`InventarioPartida`:** Ítems almacenados por partida (`IdInventario` PK, `IdPartida` FK, ítem, cantidad).
5. **`EstadoMisionPartida`:** Seguimiento de objetivos por partida (`IdEstado` PK, `IdPartida` FK, misión, estado).

---

## 4. Guía de Instalación, Compilación y Mantenimiento (Para Desarrolladores)
Cualquier ingeniero puede clonar, compilar y desplegar el proyecto de forma autónoma siguiendo estos pasos:

1. **Clonar el repositorio:**
   ```bash
   git clone [https://github.com/Jul-Lar/NEXUS-Proyecto.git](https://github.com/Jul-Lar/NEXUS-Proyecto.git)

```

2. **Desplegar la Base de Datos:**
* Abrir **SQL Server Management Studio (SSMS)**.
* Ejecutar el script **`01_NEXUS_DB_Completa.sql`** para generar automáticamente la base de datos `NEXUS_DB` y sus tablas.


3. **Abrir y Configurar en Visual Studio 2022:**
* Abrir la solución `NexusForms.sln` (requiere la carga de trabajo *Desarrollo de escritorio de .NET*).
* Restaurar los paquetes NuGet (`OpenCvSharp4`, `System.Speech`, conector SQL).
* Configurar la cadena de conexión (`ConnectionString`) en el archivo de configuración local apuntando a la instancia de SQL Server del entorno. *(Por seguridad, el repositorio no incluye credenciales productivas).*


4. **Compilar y Generar Distribuible:**
* **Ejecución en desarrollo:** Presionar `F5` (`Debug | Any CPU`).
* **Publicación ClickOnce:** Clic derecho sobre el proyecto `NexusForms` $\rightarrow$ **Publicar** $\rightarrow$ generar paquete en carpeta `app.publish` (incluyendo carpetas `Application Files`, `Assets` y `runtimes`).



```

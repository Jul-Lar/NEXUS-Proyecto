Markdown
# NEXUS OS — Release Candidate 1 (`v1.0.0-rc.1`)

Videojuego espacial y simulador de cabina interactiva desarrollado en **C# (.NET 8 Windows Forms)** con renderizado GDI+ a 60 FPS, reconocimiento biométrico facial (`OpenCvSharp4`), síntesis de voz (`System.Speech`), soporte para mandos físicos/móviles y persistencia relacional en **SQL Server**.

---

## 1. Requisitos del Sistema
* **Sistema Operativo:** Windows 10 / Windows 11 (x64).
* **Runtime:** [.NET 8.0 Desktop Runtime](https://dotnet.microsoft.com/es-es/download/dotnet/8.0).
* **Base de Datos:** Microsoft SQL Server 2019 / 2022 (instancia `.\SQLEXPRESS` con Autenticación de Windows habilitada).
* **Hardware opcional:** Cámara web (para acceso biométrico facial), altavoces/auriculares (para asistente de voz IA) y mando USB/Bluetooth DirectInput.

---

## 2. Instalación, Configuración y Ejecución

### Opción A — Ejecución rápida mediante paquete Release (Recomendada para QA)
1. Descarga el archivo `NEXUS-v1.0.0-rc.1-win-x64.zip` desde la sección **Releases (`v1.0.0-rc.1`)** de este repositorio y descomprímelo.
2. Abre **SQL Server Management Studio (SSMS)**, conéctate a `.\SQLEXPRESS` y ejecuta el script `NEXUS_DB.sql` incluido en la carpeta para crear la base de datos y las 5 tablas iniciales.
3. Ejecuta **`NEXUS.exe`**.

### Opción B — Compilación desde código fuente
1. Clona el repositorio:
   ```bash
   git clone [https://github.com/Jul-Lar/NEXUS-Proyecto.git](https://github.com/Jul-Lar/NEXUS-Proyecto.git)
Ejecuta NEXUS_DB.sql en tu instancia local .\SQLEXPRESS.

Abre la solución .sln en Visual Studio 2022, restaura los paquetes NuGet (Microsoft.Data.SqlClient, OpenCvSharp4) y presiona F5 (o compila en modo Release).

3. Datos y Flujo de Prueba para QA
Inicio de sesión estándar: Escribe cualquier nombre de piloto en la pantalla inicial (ej. Comandante_QA) y presiona Iniciar para crear un perfil nuevo en SQL Server con 100 de Energía, 100 de Estabilidad y la nave Caza Estelar V-9.

Acceso Biométrico Facial (Opcional): Presiona Registrar Rostro frente a la cámara web y luego Acceso Facial para validar la autenticación automática y la carga de partida guardada.

Controles en cabina y minijuegos:

Teclado: Flechas direccionales o W A S D para movimiento, Espacio para disparo/salto.

Mando físico / móvil: Compatible automáticamente mediante winmm.dll (botones X, Cuadrado, Círculo, Triángulo).

Persistencia (Guardar / Continuar): Realiza un salto de sector o completa un minijuego (Aviones 1945 / Exploración Metal Slug), cierra el juego, vuelve a abrirlo y entra a Base de Datos de Partidas para verificar que tu XP, FragmentosDatos, inventario y estado de misión se conservaron en NEXUS_DB.

4. Funcionalidades Disponibles (v1.0.0-rc.1)
Cabina principal interactiva con telemetría en tiempo real (Energía, Estabilidad, Peligro, XP y Escudos).

Dos modos de minijuego integrados a 60 FPS (FormAviones1945 y FormExploracionMetalSlug con niebla de guerra).

Autenticación biométrica facial con cámara web (OpenCvSharp4) y retroalimentación por voz (System.Speech).

Soporte nativo para mandos DirectInput/PlayStation y control remoto móvil.

Guardado transaccional completo (CRUD) en SQL Server (Jugadores, Naves, Partidas, InventarioPartida, EstadoMisionPartida).

5. Limitaciones Conocidas
Cadena de conexión fija: La conexión apunta por defecto a Server=.\SQLEXPRESS;Database=NEXUS_DB;Trusted_Connection=True; en GestorGuardado.cs (pendiente extraer a appsettings.json).

Consultas T-SQL embebidas: Las operaciones contra SQL Server usan consultas parametrizadas directas en C# en lugar de procedimientos almacenados.

Almacenamiento biométrico local: Los perfiles faciales se guardan en carpetas locales de la PC y aún no se sincronizan dentro de SQL Server.


Luego entra a la pestaña **Issues** de `Jul-Lar/NEXUS-Proyecto` y abre **3 Issues** rápidos con esos mismos títulos:
1. `Extraer cadena de conexión a archivo externo appsettings.json`
2. `Migrar consultas T-SQL de GestorGuardado a Procedimientos Almacenados`
3. `Almacenar perfiles biométricos faciales en tabla SQL Server`

---

### Paso 4: Publicar el Release `v1.0.0-rc.1` en GitHub
1. Ve a la página principal de `[https://github.com/Jul-Lar/NEXUS-Proyecto](https://github.com/Jul-Lar/NEXUS-Proyecto)`.
2. A la derecha, haz clic en **Releases** $\rightarrow$ **Draft a new release** (Crear un nuevo lanzamiento).
3. En **Choose a tag**, escribe exactamente **`v1.0.0-rc.1`** y haz clic en **Create new tag: v1.0.0-rc.1 on publish**.
4. En **Release title**, escribe: **`NEXUS OS v1.0.0-rc.1 (Release Candidate 1)`**.
5. En la descripción, pega estas notas de versión:

```markdown
## NEXUS OS — Release Candidate 1 (`v1.0.0-rc.1`)

Primera versión candidata oficial lista para evaluación de Quality Assurance (QA).

### Funcionalidades Disponibles
- **Cabina Principal & Telemetría:** Gestión de energía, estabilidad, nivel de peligro, experiencia (XP), fragmentos de datos e inventario en tiempo real.
- **Minijuegos Integrados (60 FPS):** Modo combate aéreo (`FormAviones1945`) y modo exploración con niebla de guerra (`FormExploracionMetalSlug`).
- **Biometría & Voz:** Registro e inicio de sesión por reconocimiento facial (`OpenCvSharp4`) con asistente de voz (`System.Speech`).
- **Controladores:** Soporte para teclado, mandos USB/DirectInput y control móvil.
- **Persistencia en SQL Server (`NEXUS_DB`):** Guardado y recuperación transaccional de partidas, jugadores, naves, inventario y estado de misión.

### Mejoras Realizadas en RC1
- Incorporación del script completo de creación de base de datos (`NEXUS_DB.sql`) en el repositorio.
- Documentación técnica completa (`ENGINEERING_REVIEW.md`) y guía de despliegue/pruebas para QA en `README.md`.
- Empaquetado binario listo para ejecución directa en Windows x64.

### Limitaciones Conocidas
- La cadena de conexión requiere una instancia local `.\SQLEXPRESS` con Autenticación de Windows.
- Las consultas SQL se ejecutan mediante sentencias parametrizadas en `GestorGuardado.cs` (pendiente migración a Stored Procedures).
- Los vectores de reconocimiento facial se almacenan localmente en el equipo cliente.
Abajo, donde dice Attach binaries by dropping them here or selecting them, arrastra tu archivo NEXUS-v1.0.0-rc.1-win-x64.zip.

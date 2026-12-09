# 📖 Manual de Usuario — NEXUS (v1.0.0)

**NEXUS** es un videojuego táctico y de exploración espacial desarrollado en C# (.NET 8 Windows Forms) con integración de visión artificial (`OpenCvSharp4`), síntesis de voz (`System.Speech`) y persistencia de partidas en SQL Server.

---

## 1. Requisitos del Sistema
* **Sistema Operativo:** Windows 10 o Windows 11 (x64).
* **Base de Datos:** Microsoft SQL Server (Express o Developer) / SQL Server Management Studio (SSMS).
* **Hardware adicional (Opcional):** Cámara web (para funciones de reconocimiento/interacción visual mediante OpenCV) y salida de audio.

---

## 2. Instalación y Configuración Inicial

### Paso 1: Configurar la Base de Datos
1. Abre **SQL Server Management Studio (SSMS)** y conéctate a tu instancia local (ej. `localhost` o `.\SQLEXPRESS`).
2. Abre el archivo **`01_NEXUS_DB_Completa.sql`** (incluido en el Release y en la raíz del repositorio).
3. Ejecuta el script completo (`F5`) para crear la base de datos `NEXUS_DB` y sus tablas (`Jugadores`, `Naves`, `Partidas`, `InventarioPartida`, `EstadoMisionPartida`).

### Paso 2: Instalar el Videojuego
1. Descarga **`NEXUS_Instalador_v1.0.0.zip`** desde la sección **Releases** de GitHub y descomprímelo.
2. Ejecuta **`setup.exe`** (o **`NexusForms.application`**) para iniciar el instalador ClickOnce.
3. Si Windows SmartScreen muestra una advertencia de editor desconocido, haz clic en **Más información $\rightarrow$ Ejecutar de todas formas**.

*(Inserta aquí una captura de pantalla del instalador / pantalla de inicio)*

---

## 3. Guía de Uso Paso a Paso

### 3.1. Pantalla de Inicio y Selección de Perfil
Al abrir **NEXUS**, accederás al menú principal donde podrás:
* **Nueva Partida:** Registra un nuevo comandante (`Jugadores`), selecciona tu nave inicial (`Naves`) y comienza la campaña desde el sector inicial.
* **Cargar / Continuar Partida:** Selecciona una partida previamente guardada desde SQL Server para retomar exactamente en el mismo estado, ubicación, inventario y progreso de misión.

*(Inserta aquí una captura del Menú Principal / Selección de Nave)*

### 3.2. Controles y Mecánicas Principales
* **Navegación y Exploración:** Utiliza los botones de interfaz y controles en pantalla para desplazarte entre sectores, gestionar recursos y tomar decisiones tácticas.
* **Gestión de Inventario (`InventarioPartida`):** Consulta los ítems recolectados, equipa mejoras en tu nave y administra suministros en tiempo real.
* **Bitácora de Misiones (`EstadoMisionPartida`):** Revisa los objetivos activos, misiones completadas y el avance narrativo.
* **Asistente de Voz y Visión:** El sistema integra retroalimentación auditiva (`System.Speech`) y procesamiento visual (`OpenCvSharp4`) durante eventos clave de la misión.

*(Inserta aquí una captura de la pantalla de juego / inventario)*

### 3.3. Guardar y Salir
* Haz clic en el botón **Guardar Partida** en cualquier punto seguro del juego. El sistema confirmará mediante un mensaje en pantalla que el estado de tu jugador, nave, inventario y misiones se sincronizó con SQL Server.

---

## 4. Solución de Problemas Frecuentes
* **Error de conexión a SQL Server:** Verifica que el servicio de SQL Server esté iniciado y que la cadena de conexión en `App.config` / configuración apunte correctamente a tu servidor local y a la base de datos `NEXUS_DB`.
* **El instalador no inicia:** Asegúrate de descomprimir toda la carpeta `app.publish` antes de ejecutar `setup.exe`, manteniendo intacta la subcarpeta `Application Files`.

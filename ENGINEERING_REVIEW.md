```markdown
# ENGINEERING REVIEW — NEXUS OS
**Autor:** Julio Lara (`Jul-Lar`)  
**Repositorio:** `https://github.com/Jul-Lar/NEXUS-Proyecto`  

---

## MISIÓN 01 — Technical Assessment

### 1. Lógica de programación (variables, condicionales y ciclos)
* **Ubicación:** `ControlMando.cs` — Método `Leer()` (líneas 54–88)
* **Código seleccionado:**
```csharp
for (int id = 0; id < 16; id++)
{
    if (joyGetPosEx(id, ref info) == 0)
    {
        estado.Conectado = true;

        // Joystick izquierdo
        if (info.dwXpos < 20000) estado.Izquierda = true;
        if (info.dwXpos > 45000) estado.Derecha = true;
        if (info.dwYpos < 20000) estado.Arriba = true;
        if (info.dwYpos > 45000) estado.Abajo = true;

        // Botones PlayStation / DirectInput
        if ((info.dwButtons & 1) != 0) estado.BotonAcuchillar = true; // Cuadrado
        if ((info.dwButtons & 2) != 0) estado.BotonSaltar = true;     // X
        if ((info.dwButtons & 4) != 0) estado.BotonDisparar = true;   // Círculo
        if ((info.dwButtons & 8) != 0) estado.BotonEspecial = true;   // Triángulo
    }
}

```

* **Explicación e importancia en el videojuego:** Este bloque recorre mediante un ciclo `for` los 16 puertos de controladores de Windows (`winmm.dll`) y evalúa mediante condicionales `if` y operaciones a nivel de bits (`&`) los ejes analógicos y botones presionados. Es fundamental porque traduce las entradas físicas de un mando USB/Bluetooth (o del mando remoto móvil) en acciones de movimiento, salto y disparo dentro de todos los modos de juego de NEXUS.

---

### 2. Arreglos o colecciones (`List<T>`, `Dictionary<TKey, TValue>` y matrices `[,]`)

* **Ubicación:** `FormExploracionMetalSlug.cs` — Estructuras del mundo y entidades (líneas 47–96)
* **Código seleccionado:**

```csharp
// Matriz bidimensional para Niebla de Guerra y colecciones genéricas de entidades
private bool[,] zonaDescubierta = new bool[MUNDO_W / CELDA_NIEBLA + 1, MUNDO_H / CELDA_NIEBLA + 1];
private List<PersonajeJugable> catalogoExploradores = new List<PersonajeJugable>();
private List<GuardianEnemigo> enemigos = new List<GuardianEnemigo>();
private List<ProyectilAventura> proyectiles = new List<ProyectilAventura>();
private List<GemaMundo> gemas = new List<GemaMundo>();

```

* **Explicación e importancia en el videojuego:** Se emplea una matriz bidimensional (`bool[,]`) para rastrear qué sectores del mapa de $3000 \times 2400$ píxeles han sido explorados, junto con colecciones dinámicas `List<T>` para administrar en tiempo real múltiples enemigos, proyectiles, gemas y exploradores jugables. Esto permite crear, actualizar y eliminar entidades dinámicamente a 60 FPS durante el combate y la exploración.

---

### 3. Programación orientada a objetos (Herencia, Abstracción y Encapsulamiento)

* **Ubicación:** `NexusMotor.cs` — Jerarquía de clases `Personaje`, `EntidadSistema`, `Robot`, `Enemigo` y `Jugador` (líneas 247–307)
* **Código seleccionado:**

```csharp
public abstract class Personaje
{
    public string Nombre { get; set; } = "Explorador";
    public int Salud { get; set; } = 100;
}

public class EntidadSistema : Personaje
{
    public string Tipo { get; set; } = "Anomalía";
    public int NivelAmenaza { get; set; } = 1;
}

public class Robot : EntidadSistema
{
    public Robot()
    {
        Nombre = "Centinela Autónomo KX-4";
        Tipo = "Dron de Defensa";
        Salud = 90;
        NivelAmenaza = 2;
    }
}

public class Jugador : Personaje
{
    public string RealidadAsignada { get; set; } = "IRIS-07";
    public string NaveAsignada { get; set; } = "Caza Estelar V-9";
    public int FragmentosDatos { get; set; } = 0;
    public int XP { get; set; } = 0;
    public Dictionary<string, int> Inventario { get; set; } = new Dictionary<string, int>();
}

```

* **Explicación e importancia en el videojuego:** Aplica **abstracción** mediante la clase base `Personaje` y **herencia** hacia las entidades hostiles (`Robot`, `Enemigo`) y el perfil del jugador (`Jugador`). Esto evita duplicar atributos comunes (`Nombre`, `Salud`) y encapsula el estado completo del piloto (XP, fragmentos, inventario, nave y realidad asignada) para sincronizarlo entre la cabina principal, los minijuegos y SQL Server.

---

### 4. Formularios y eventos en Windows Forms

* **Ubicación:** `FormInicio.cs` — Métodos `ConstruirPanelBiometria()` y `DesbloquearAccesoPorRostro()` (líneas 352–534)
* **Código seleccionado:**

```csharp
btnRegistrarRostro.Click += BtnRegistrarRostro_Click;
btnAccesoFacial.Click += BtnAccesoFacial_Click;

timerCamara.Interval = 33;
timerCamara.Tick += TimerCamara_Tick;

private void DesbloquearAccesoPorRostro(string nombrePiloto)
{
    txtNombre.Text = nombrePiloto;
    AsistenteVozIA.ResponderConVoz($"Acceso concedido. Bienvenido Comandante {nombrePiloto}.");

    var partidaExistente = GestorGuardado.ObtenerTodas()
        .FirstOrDefault(p => p.Nombre.Equals(nombrePiloto, StringComparison.OrdinalIgnoreCase));

    if (partidaExistente != null)
    {
        Jugador jGuardado = GestorGuardado.ConvertirAJugador(partidaExistente);
        AbrirCabina(jGuardado);
    }
    else
    {
        btnIniciar.PerformClick();
    }
}

```

* **Explicación e importancia en el videojuego:** Vincula controles visuales (`PictureBox`, `Button`, `TextBox`) con eventos `Click` y un `Timer` de 33 ms (~30 FPS) para procesar fotogramas de la cámara web con `OpenCvSharp4`, validar la identidad biométrica del piloto y abrir automáticamente el formulario principal de cabina (`FormJuego`) cargando su última partida desde la base de datos.

---

### 5. Integración de C# con SQL Server

* **Ubicación:** `GestorGuardado.cs` — Métodos `ObtenerTodas()`, `Guardar()` y `EliminarPartida()` (líneas 36–295)
* **Código seleccionado:**

```csharp
public static string CadenaConexion { get; set; } =
    "Server=.\\SQLEXPRESS;Database=NEXUS_DB;Trusted_Connection=True;TrustServerCertificate=True;";

using (SqlConnection conn = new SqlConnection(CadenaConexion))
{
    conn.Open();
    string sql = @"
        SELECT p.IdPartida, j.Nombre, p.RealidadAsignada, n.NombreNave,
               j.ColorTemaArgb, j.EsElite, p.NivelEnergia, p.NivelEstabilidad,
               p.NivelPeligro, p.FragmentosDatos, p.XP, p.EscudosActivos,
               p.FechaGuardado,
               ISNULL(m.ZonaAlcanzada, 0) AS ZonaAlcanzada,
               ISNULL(m.NucleoEncontrado, 0) AS NucleoEncontrado,
               ISNULL(m.EntidadSobrevivida, 0) AS EntidadSobrevivida
        FROM Partidas p
        INNER JOIN Jugadores j ON p.IdJugador = j.IdJugador
        INNER JOIN Naves n ON p.IdNave = n.IdNave
        LEFT JOIN EstadoMisionPartida m ON p.IdPartida = m.IdPartida
        ORDER BY p.FechaGuardado DESC";

    using (SqlCommand cmd = new SqlCommand(sql, conn))
    using (SqlDataReader reader = cmd.ExecuteReader())
    {
        // Lectura y mapeo a objetos RegistroPartida
    }
}

```

* **Explicación e importancia en el videojuego:** Conecta la aplicación Windows Forms con la base de datos relacional `NEXUS_DB` en SQL Server utilizando `Microsoft.Data.SqlClient` (`SqlConnection`, `SqlCommand`, `SqlDataReader` y `SqlTransaction` con consultas parametrizadas). Garantiza la integridad transaccional al guardar o actualizar simultáneamente el perfil del jugador, su nave, las métricas de la partida, el inventario y el estado de la misión.

---

## MISIÓN 02 — Database Assessment

### Matriz de Operaciones CRUD (`NEXUS_DB` — 5 Tablas Relacionadas)

| Tabla | Create (Insertar) | Read (Consultar) | Update (Actualizar) | Delete (Eliminar) | Observaciones / Implementación en `GestorGuardado.cs` |
| --- | --- | --- | --- | --- | --- |
| **`Jugadores`** | Sí | Sí | Sí | No | Inserta nuevo piloto (`OUTPUT INSERTED.IdJugador`) o actualiza `EsElite` y `ColorTemaArgb` si ya existe por `Nombre`. |
| **`Naves`** | Sí | Sí | No | No | Consulta el catálogo inicial (`IdNave`) e inserta nuevas naves personalizadas si no existen. |
| **`Partidas`** | Sí | Sí | Sí | Sí | Operación CRUD completa: inserta nueva sesión (`IdPartida`), consulta historial con `INNER JOIN`, actualiza métricas/XP y elimina partidas (`DELETE FROM Partidas WHERE IdPartida = @id`). |
| **`InventarioPartida`** | Sí | Sí | Sí | Sí | Relación `1:N` con `ON DELETE CASCADE`; sincroniza cada ítem y cantidad del diccionario `Jugador.Inventario`. |
| **`EstadoMisionPartida`** | Sí | Sí | Sí | Sí | Relación `1:1` (`UNIQUE`) con `ON DELETE CASCADE`; persiste los indicadores booleanos `ZonaAlcanzada`, `NucleoEncontrado` y `EntidadSobrevivida`. |

### Verificación de Guardar y Continuar Partida

* **Guardar partida:** Verificado y operativo mediante transacciones atómicas (`BeginTransaction()` / `Commit()` / `Rollback()`) en `GestorGuardado.Guardar(jugador)`. Se ejecuta automáticamente al completar acciones en cabina, realizar saltos de sector, finalizar minijuegos (`FormAviones1945` y `FormExploracionMetalSlug`) o cerrar la sesión.
* **Continuar partida:** Verificado y operativo mediante `GestorGuardado.ObtenerTodas()` y `ConvertirAJugador(reg)`:
1. Desde la interfaz **Base de Datos de Partidas** en `FormInicio`, permitiendo inspeccionar, cargar o eliminar cualquier registro guardado.
2. Automáticamente tras la autenticación por reconocimiento facial (`DesbloquearAccesoPorRostro()`), recuperando la partida más reciente del piloto identificado.



### Principales Mejoras Pendientes en Base de Datos

1. **Configuración externa de `CadenaConexion` (`appsettings.json`):** Extraer la cadena de conexión (`Server=.\SQLEXPRESS;Database=NEXUS_DB...`) hacia un archivo de configuración externo para alternar sin recompilar entre el servidor local y la instancia centralizada en Proxmox.
2. **Procedimientos Almacenados (Stored Procedures):** Migrar las consultas T-SQL embebidas en `GestorGuardado.cs` a procedimientos almacenados (`sp_GuardarPartidaCompleta`, `sp_ListarPartidas`) para mejorar el rendimiento y la seguridad.
3. **Tabla `BiometriaPilotos` y `RankingGlobal`:** Registrar en SQL Server las rutas/vectores de las muestras faciales vinculadas a `IdJugador` y crear una tabla de puntuaciones máximas compartidas entre todos los jugadores conectados.

---

## MISIÓN 03 — Infrastructure Request (Proxmox)

### Solicitud Preliminar de Infraestructura — NEXUS OS

1. **¿Qué componentes del producto necesitan instalarse en un servidor?**
* **Motor de Base de Datos SQL Server (`NEXUS_DB`):** Para centralizar las 5 tablas relacionales (`Jugadores`, `Naves`, `Partidas`, `InventarioPartida`, `EstadoMisionPartida`) y permitir que los jugadores accedan a su progreso desde cualquier terminal.
* **Servicio Intermediario / Relay de Red (`ControlMovilServer`):** Para enrutar los comandos del mando táctil móvil y las sesiones multijugador (`pnlMultijugador`) entre clientes en distintas subredes.
* **Servidor Web de Distribución (`ClickOnce`):** Para alojar el instalador (`setup.exe` y manifiesto `.application`) y distribuir actualizaciones automáticas del cliente de escritorio.
* *(El cliente Windows Forms con renderizado GDI+ a 60 FPS, captura de cámara `OpenCvSharp4` y síntesis de voz `System.Speech` se ejecuta localmente en la PC del usuario).*


2. **¿Qué sistema operativo y software se necesitan?**
* **Sistema Operativo:** Windows Server 2022 Standard (o Ubuntu Server 22.04 LTS ejecutando SQL Server en contenedor y .NET 8 Runtime).
* **Software requerido:**
* Microsoft SQL Server 2022 (Express o Standard).
* .NET 8.0 Runtime / ASP.NET Core Runtime.
* Servidor web IIS o Nginx (para publicación ClickOnce y proxy inverso del control móvil).




3. **¿Cuántos recursos se requieren (vCPU, RAM y almacenamiento)?**
* **vCPU:** 2 núcleos virtuales (2 vCPU).
* **Memoria RAM:** 4 GB de RAM.
* **Almacenamiento:** 30 GB de disco SSD.


4. **¿Qué motor de base de datos y versión se utilizan?**
* **Microsoft SQL Server 2022** (compatible con el esquema T-SQL `NEXUS_DB` y el proveedor `Microsoft.Data.SqlClient`).


5. **¿Cómo se conectarán los usuarios o las aplicaciones al servidor?**
* **Cliente de escritorio NEXUS OS (C#):** Mediante protocolo **TCP/IP (puerto 1433)** con cifrado TLS (`Encrypt=True`) hacia SQL Server para ejecutar las operaciones de `GestorGuardado`.
* **Mando Móvil Web y descargas ClickOnce:** Mediante **HTTP/HTTPS (puertos 80/443 y 8085)** desde dispositivos móviles o clientes en la red institucional/VPN.


6. **¿Qué justifica los recursos solicitados?**
* Toda la carga gráfica (60 FPS en GDI+), la visión artificial (`OpenCvSharp4`) y la síntesis de audio (`winmm.dll` / `System.Speech`) se procesan localmente en la computadora cliente. En consecuencia, el servidor solo gestiona transacciones relacionales ligeras en SQL Server y mensajería de baja latencia para el control remoto móvil. Con **2 vCPU y 4 GB de RAM** se cubren holgadamente los 2 GB mínimos requeridos por SQL Server 2022 más los servicios de red, y **30 GB SSD** ofrecen capacidad suficiente para el sistema operativo, respaldos automáticos de `NEXUS_DB` y paquetes de despliegue.



```

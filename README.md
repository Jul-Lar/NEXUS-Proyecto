# 🚀 NEXUS — Videojuego Táctico y de Exploración Espacial (v1.0.0)

**NEXUS** es un videojuego de escritorio desarrollado en **C# (.NET 8 Windows Forms)** que combina exploración táctica, narrativa interactiva mediante síntesis de voz (`System.Speech`), visión artificial (`OpenCvSharp4`) y persistencia completa de partidas en **Microsoft SQL Server**.

---

## 📦 Descarga e Instalación Rápida (Release v1.0.0)
1. Dirígete a la sección **[Releases (`v1.0.0`)](https://github.com/Jul-Lar/NEXUS-Proyecto/releases)** y descarga:
   * `NEXUS_Instalador_v1.0.0.zip` (Paquete ClickOnce con `setup.exe` y `NexusForms.application`).
   * `01_NEXUS_DB_Completa.sql` (Script de creación de base de datos).
2. Ejecuta `01_NEXUS_DB_Completa.sql` en **SQL Server Management Studio (SSMS)** para desplegar `NEXUS_DB`.
3. Descomprime el instalador y ejecuta **`setup.exe`** para instalar la aplicación en Windows 10/11.

---

## 📚 Documentación Oficial del Proyecto (Hito 5)
* 📖 **[Manual de Usuario](docs/Manual%20Usuario.md):** Guía paso a paso de instalación, creación de perfil/nave, controles y guardado de partidas.
* ⚙️ **[Manual Técnico y de Despliegue](docs/Manual_Tecnico.md):** Arquitectura en capas, clases POO, modelo relacional (`NEXUS_DB`) y guía de compilación para desarrolladores.
* 🧪 **[Reporte de Pruebas y Aceptación (QA)](docs/pruebas-debugging.md):** Matriz de casos de prueba, correcciones aplicadas y limitaciones conocidas.
* 👨‍💻 **[Informe de Aportes Individuales](docs/APORTES_INDIVIDUALES.md):** Trazabilidad técnica, commits, issues y módulos desarrollados.

---

## 🎬 Presentación y Demo Comercial (Demo Day — 14/12/2026)
* 🎥 **Video Comercial (3–5 min):** `[PENDIENTE_LINK_VIDEO_YOUTUBE_O_DRIVE]`
* 📊 **Presentación de Defensa Técnica:** `[PENDIENTE_LINK_DIAPOSITIVAS]`

---

## 🛠️ Stack Tecnológico
* **Lenguaje / Framework:** C# 12 · .NET 8.0 (`net8.0-windows`) · Windows Forms
* **Base de Datos:** Microsoft SQL Server (`NEXUS_DB` — 5 tablas normalizadas, consultas SQL parametrizadas)
* **Librerías:** `OpenCvSharp4` (visión artificial) · `System.Speech` (síntesis de voz)
* **Despliegue:** ClickOnce (`app.publish`)

---

## 👤 Autor
* **Julio Lara** — [@Jul-Lar](https://github.com/Jul-Lar)  
* *Asignatura:* Programación II — Software Engineering Bootcamp 2026 | *Docente:* Ing. Diego Cárdenas S.

```

---

### Paso 2: Estructura de tus Diapositivas para la Defensa Final (`14/12/2026`)

Para asegurar los puntos de **Presentación y Mercado** y **Defensa Técnica**, arma tu presentación en **7 diapositivas concretas** (en Canva, PowerPoint o Google Slides):

1. **Portada:** Nombre del producto (**NEXUS v1.0.0**), subtítulo (*Exploración Espacial Táctica con Persistencia SQL y Síntesis de Voz*), tu nombre (`Julio Lara`) y fecha (`14/12/2026`).
2. **Problema y Propuesta de Valor:**
* *Problema:* Muchos simuladores y juegos educativos de escritorio carecen de persistencia real, escalabilidad modular e interacción multimodal (voz/visión).
* *Solución:* **NEXUS** ofrece una experiencia inmersiva en C# con guardado transaccional en SQL Server, narración auditiva (`System.Speech`) y visión por computadora (`OpenCvSharp4`).


3. **Arquitectura y Calidad Técnica en C#:**
* Muestra un esquema simple de 3 capas: **Presentación** (`NexusForms`) $\rightarrow$ **Dominio POO** (`Jugador`, `Nave`, `Partida`, `InventarioItem`, `EstadoMision`) $\rightarrow$ **Acceso a Datos** (`SqlCommand` parametrizado + `try-catch`).
* Destaca las buenas prácticas: cero credenciales hardcodeadas, prevención de inyección SQL y despliegue autónomo mediante ClickOnce.


4. **Diseño e Integración con Base de Datos (`NEXUS_DB`):**
* Muestra el diagrama o esquema de las **5 tablas** (`Jugadores`, `Naves`, `Partidas`, `InventarioPartida`, `EstadoMisionPartida`) y explica cómo se garantiza la integridad referencial al guardar y cargar partidas.


5. **Decisiones Técnicas y Problemas Resueltos:**
* *Empaquetado de dependencias nativas:* Resolución de rutas relativas incluyendo `Assets`, `runtimes` y `OpenCvSharp4` dentro del instalador ClickOnce (`app.publish`).
* *Unificación de esquema:* Consolidación de scripts en `01_NEXUS_DB_Completa.sql` para despliegue limpio en un solo paso.


6. **Demostración en Vivo (Flujo que mostrarás el lunes):**
* Iniciar aplicación $\rightarrow$ Crear Comandante y Nave $\rightarrow$ Explorar / recolectar ítem / avanzar misión (escuchando `System.Speech`) $\rightarrow$ **Guardar Partida** $\rightarrow$ Cerrar app $\rightarrow$ Volver a abrir y **Cargar Partida** mostrando que todo persiste intacto.


7. **Costos, Viabilidad y Potencial Comercial:**
* *Costos de desarrollo e infraestructura:* Stack 100 % basado en herramientas gratuitas/open-source (.NET 8, OpenCvSharp4, SQL Server Express, GitHub Releases), manteniendo el costo inicial de licenciamiento en **$0 USD** (solo horas de ingeniería).
* *Potencial comercial:* Modelo extensible como **motor de entrenamiento táctico gamificado** o **plataforma educativa interactiva** (licenciamiento B2B para institutos/colegios o distribución indie en PC).



---

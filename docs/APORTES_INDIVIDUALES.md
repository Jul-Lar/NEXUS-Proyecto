# 👨‍💻 Informe de Aportes Individuales — Hito 5

* **Estudiante:** Julio Lara (`@Jul-Lar`)
* **Asignatura:** Programación II — Software Engineering Bootcamp 2026
* **Docente:** Ing. Diego Cárdenas S.
* **Proyecto:** NEXUS — Videojuego Táctico y de Exploración Espacial
* **Repositorio Oficial:** https://github.com/Jul-Lar/NEXUS-Proyecto
* **Release Final:** https://github.com/Jul-Lar/NEXUS-Proyecto/releases/tag/v1.0.0

---

## 1. Resumen de Desarrollo y Aportes Técnicos
El desarrollo de **NEXUS** se realizó de manera integral, abarcando el diseño de arquitectura, programación orientada a objetos en C#, modelado y persistencia en SQL Server, integración de librerías multimedia/visión artificial, control de calidad y empaquetado distribuible:

1. **Arquitectura y Programación Orientada a Objetos en C# (.NET 8):**
   * Diseño e implementación de las clases de dominio (`Jugador`, `Nave`, `Partida`, `InventarioItem`, `EstadoMision`) y formularios interactivos en Windows Forms (`NexusForms`).
   * Implementación de validaciones de entrada en interfaz y manejo estructurado de excepciones (`try-catch`).
2. **Diseño e Integración de Base de Datos (SQL Server):**
   * Creación del modelo relacional normalizado en `01_NEXUS_DB_Completa.sql` / `NEXUS_DB.sql` con 5 tablas e integridad referencial.
   * Desarrollo de la capa de acceso a datos con operaciones CRUD completas y consultas SQL parametrizadas para prevenir inyección SQL.
3. **Integración de Librerías Especializadas:**
   * Incorporación de `OpenCvSharp4` para procesamiento de imagen y visión por computadora.
   * Integración de `System.Speech` para síntesis de voz narrativa y alertas auditivas en tiempo real.
4. **Empaquetado ClickOnce, QA y Documentación Profesional:**
   * Generación del instalador distribuible (`app.publish` / `setup.exe` / `NexusForms.application`).
   * Ejecución de pruebas de aceptación (`docs/pruebas-debugging.md`), gestión de Issues y redacción completa de manuales técnico y de usuario.

---

## 2. Evidencias Verificables en GitHub
* **Historial completo de Commits:** https://github.com/Jul-Lar/NEXUS-Proyecto/commits/principal
* **Gestión de Issues y Seguimiento QA:** https://github.com/Jul-Lar/NEXUS-Proyecto/issues
* **Código Fuente Principal (`NexusForms`):** https://github.com/Jul-Lar/NEXUS-Proyecto/tree/principal/NexusForms
* **Scripts de Base de Datos:** https://github.com/Jul-Lar/NEXUS-Proyecto/tree/principal/Base%20de%20datos
* **Documentación y Evidencias:** https://github.com/Jul-Lar/NEXUS-Proyecto/tree/principal/docs

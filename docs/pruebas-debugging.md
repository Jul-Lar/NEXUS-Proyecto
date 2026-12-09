# 🧪 Reporte de Pruebas y Aceptación (QA) — NEXUS

## 1. Resumen de Validación
Durante las fases de *Engineering Review*, *Release Candidate (`v1.0.0-rc.1`)* y *QA Day*, se validaron los flujos críticos del sistema para garantizar estabilidad, persistencia en base de datos y experiencia de usuario.

---

## 2. Matriz de Casos de Prueba

| ID | Módulo / Requisito | Descripción de la Prueba | Resultado Esperado | Resultado Obtenido | Estado |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **CP-01** | Instalación ClickOnce | Descomprimir el paquete del Release y ejecutar `setup.exe` en un equipo limpio. | Instalación exitosa sin errores de dependencias faltantes (`OpenCvSharp4`, `Assets`). | Instalado y ejecutado correctamente. | ✅ Aprobado |
| **CP-02** | Base de Datos | Ejecutar `01_NEXUS_DB_Completa.sql` en SQL Server Management Studio. | Creación limpia de `NEXUS_DB` y sus 5 tablas con llaves primarias y foráneas. | Script ejecutado sin errores. | ✅ Aprobado |
| **CP-03** | CRUD — Creación | Registrar nuevo jugador, elegir nave e iniciar partida. | Inserción correcta en `Jugadores`, `Naves` y `Partidas`. | Registro persistido en SQL Server. | ✅ Aprobado |
| **CP-04** | Persistencia (Guardar/Cargar) | Guardar avance, cerrar la aplicación, volver a abrir y cargar la partida. | Recuperación exacta de ubicación, inventario (`InventarioPartida`) y misiones (`EstadoMisionPartida`). | Datos restaurados al 100 %. | ✅ Aprobado |
| **CP-05** | Validación y Excepciones | Intentar guardar/cargar con el servicio de SQL Server detenido o campos vacíos. | El sistema valida entradas vacías y captura `SqlException` mostrando alerta amigable sin cerrarse abruptamente. | Excepción controlada correctamente. | ✅ Aprobado |
| **CP-06** | Multimedia y Audio | Activar eventos narrativos con `System.Speech` y carga de recursos `Assets`. | Reproducción fluida de voz e imágenes sin bloqueo de la interfaz. | Funcionamiento estable. | ✅ Aprobado |

---

## 3. Correcciones Realizadas tras Revisión Técnica y QA
* **Empaquetado completo de recursos:** Se incluyó la carpeta `Assets`, `runtimes` y las librerías nativas de `OpenCvSharp4` dentro de `app.publish` para evitar errores de rutas relativas al instalar en otra PC.
* **Script SQL consolidado:** Se unificó la estructura completa de tablas y relaciones en `01_NEXUS_DB_Completa.sql` reemplazando scripts parciales.
* **Control de excepciones en acceso a datos:** Se reforzaron los bloques `try-catch` en las operaciones de lectura/escritura hacia SQL Server.

---

## 4. Limitaciones Conocidas (Registradas en Issues)
* **Configuración de cadena de conexión:** Requiere ajustar el nombre de la instancia de SQL Server si el equipo destino no utiliza la instancia por defecto.
* **Dependencia de cámara física:** Los módulos que utilizan captura en vivo de `OpenCvSharp4` requieren una webcam conectada; en equipos sin cámara se omite el flujo visual sin afectar la jugabilidad base.

# Especificación y Entregables — Sistema Burok (Honduras)

---

## 1. Situación Problemática

En Honduras, formalizar una micro, pequeña o mediana empresa (PyME) toma en promedio **1,933 horas**, mientras que su mantenimiento operativo anual requiere apenas **242 horas**. Esta barrera inicial obliga a emprendedores a realizar trámites repetitivos y presenciales entre el Instituto de la Propiedad (IP), el SAR, la Alcaldía Municipal, MiAmbiente y ARSA, consumiendo su capital semilla antes de empezar a facturar y empujando a más del 70% del sector productivo hacia la informalidad.

---

## 2. Enunciado

Desarrollar una aplicación de escritorio en **Java (Swing)** conectada a **Microsoft SQL Server (`burok_db`)** bajo arquitectura MVC y DAO, orientada a organizar y acelerar la formalización de PyMEs en Honduras. El sistema centraliza el registro de emprendedores y empresas, valida una sola vez sus documentos en un Expediente Único, calcula la ruta crítica y el costo en Lempiras (L.), simula el avance entre ventanillas aplicando Silencio Administrativo Positivo en bajo riesgo y genera reportes gráficos en Java 2D.

---

## 3. Requerimientos Funcionales

* **RF-01 Gestión de emprendedores:** Registrar, listar, eliminar y deshacer (`Undo`) solicitantes con validación de DNI único.
* **RF-02 Gestión de empresas y CIIU:** Asociar empresas a un emprendedor registrando RTN, forma jurídica, actividad CIIU, categoría de riesgo (1–4), municipio y capital semilla.
* **RF-03 Catálogo regulatorio:** Mantener los trámites oficiales (IP, SAR, Alcaldía, Bomberos, MiAmbiente, ARSA) con horas tradicionales, horas Burok, costo en Lempiras y plazo SLA.
* **RF-04 Expediente Único Digital:** Administrar y validar los 4 documentos base por empresa (`DOC-01` a `DOC-04`) sin duplicarlos entre instituciones.
* **RF-05 Ruta crítica y seguimiento multihilo:** Generar el expediente de formalización y simular el recorrido por ventanillas en segundo plano con barra de progreso.
* **RF-06 Liquidación financiera:** Calcular subtotales municipales y centrales, validar el monto recibido y registrar pagos y cambio en Lempiras.
* **RF-07 Analítica Java 2D:** Mostrar gráficos de barras con el ahorro de horas por entidad y el estado de los expedientes en base de datos.

---

## 4. Reglas de Negocio

* **RN-01 Códigos únicos:** No se permiten códigos duplicados en emprendedores, empresas, trámites o expedientes.
* **RN-02 Capital y costos positivos:** El capital semilla de una empresa debe ser mayor a `L. 0.00` y los costos de catálogo no pueden ser negativos.
* **RN-03 Bloqueo por documentos incompletos:** No se puede iniciar la simulación de ventanillas si falta algún documento validado en el Expediente Único (`DocumentoFaltanteException`).
* **RN-04 Silencio Administrativo Positivo:** Si una empresa es **Categoría de Riesgo 1 (Bajo Impacto)** y un trámite municipal o ambiental supera su plazo SLA, el sistema lo aprueba automáticamente como `SILENCIO_POSITIVO`.
* **RN-05 Control de ejecución única:** Un mismo expediente no puede procesarse en dos hilos simultáneos.
* **RN-06 Liquidación condicionada:** Solo se liquidan expedientes en estado `APROBADO` o `SILENCIO_POSITIVO`, y el monto recibido debe cubrir el total oficial (`PresupuestoInsuficienteException`).

---

## 5. Consultas y Reportes

* **Consultas en pantalla:**
  * Panel principal con 4 métricas en tiempo real (empresas registradas, trámites pendientes, completados y horas estimadas).
  * Filtro de expedientes por municipio y búsqueda directa por código de empresa (`EmpresaNoEncontradaException` si no existe).
  * Consulta de documentos validados por empresa y seguimiento de días transcurridos vs. SLA.
* **Reportes y liquidaciones:**
  * Desglose financiero por expediente (Subtotal Municipal, Subtotal Gobierno Central, Total en Lempiras, ahorro en horas) e historial de liquidaciones emitidas (`LIQ-XXX`).
  * Gráficos manuales en **Java 2D (`CanvasReporte2D`)**: comparativa de *Horas Tradicionales vs. Burok por Entidad* y *Expedientes en SQL Server por Estado*.

---

## 6. Requerimientos Técnicos

* **Lenguaje y JDK:** Java 17 LTS o superior (interfaz gráfica Swing, `Graphics2D`, concurrencia con `Runnable` y `SwingUtilities.invokeLater`).
* **Base de datos:** Microsoft SQL Server 2019/2022 (puerto TCP `1433`, base `burok_db`).
* **Driver JDBC:** `mssql-jdbc-12.8.1.jre11.jar` (incluido en `lib/` y declarado en `pom.xml`).
* **Arquitectura:** Patrón MVC con capa DAO (`main`, `conexion`, `modelo`, `repositorio`, `controlador`, `vista`, `excepciones`, `hilos`) y estructura `Stack` para deshacer registros.

---

## 7. Documentos Entregables

### 7.1 Diagrama Entidad-Relación y Diccionario de Datos

```mermaid
erDiagram
    EMPRENDEDORES ||--o{ EMPRESAS : posee
    EMPRESAS ||--o{ EXPEDIENTES : genera
    EMPRESAS ||--o{ EXPEDIENTE_DOCUMENTOS : adjunta
    EXPEDIENTES ||--|{ EXPEDIENTE_TRAMITES : contiene
    TRAMITES_CATALOGO ||--o{ EXPEDIENTE_TRAMITES : define
    EXPEDIENTES ||--o| LIQUIDACIONES : liquida
```

| Tabla | Llave Primaria | Columnas principales y llaves foráneas |
| :--- | :--- | :--- |
| `emprendedores` | `codigo` | `nombre_completo`, `dni` (UNIQUE), `telefono`, `correo`, `direccion`. |
| `empresas` | `codigo` | `nombre_comercial`, `rtn`, `forma_juridica`, `codigo_ciiu`, `categoria_riesgo`, `municipio`, `capital_semilla`, FK `emprendedor_codigo`. |
| `tramites_catalogo` | `codigo` | `entidad`, `etapa`, `nombre`, `horas_tradicionales`, `horas_burok`, `costo_oficial_lps`, `plazo_sla_dias`. |
| `expedientes` | `numero_expediente` | `fecha_creacion`, FK `empresa_codigo`, `horas_tradicionales_est`, `horas_burok_est`, `estado_global`, `liquidado`. |
| `expediente_tramites` | `id` (IDENTITY) | FK `numero_expediente`, FK `tramite_codigo`, `dias_transcurridos`, `estado`, `silencio_positivo`. |
| `expediente_documentos` | `id` (IDENTITY) | FK `empresa_codigo`, `codigo_doc`, `nombre_documento`, `entidad_emisora`, `validado`. |
| `liquidaciones` | `numero_liquidacion` | `fecha`, FK `numero_expediente`, `subtotal_municipal`, `subtotal_central`, `timbres_honorarios`, `total_lps`, `monto_recibido`, `cambio`. |

---

### 7.2 Script SQL de Creación y Datos de Prueba

Ubicado en [schema_burok_sqlserver.sql](file:///Users/hectormurillo/Documents/proyectos%20ai/Burok/database/schema_burok_sqlserver.sql). Crea la base `burok_db`, sus 7 tablas con integridad referencial (`ON DELETE CASCADE`) e inserta de forma idempotente los datos de prueba: 6 trámites regulatorios (`TR-01` a `TR-06`), 2 emprendedores, 3 empresas (`PYM-001` a `PYM-003`), 8 documentos base, 3 expedientes y 1 liquidación.

---

### 7.3 Manual Breve de Ejecución, Configuración y Uso

1. **Base de datos:** Abrir `database/schema_burok_sqlserver.sql` en SSMS (o `sqlcmd`) y ejecutarlo sobre SQL Server en el puerto `1433`.
2. **Credenciales:** Verificar `URL`, `USER` y `PASSWORD` en `src/main/java/conexion/ConexionSQLServer.java`.
3. **Compilar y ejecutar (Windows PowerShell):**
   ```powershell
   New-Item -ItemType Directory -Force -Path bin | Out-Null
   $files = Get-ChildItem -Recurse -Filter *.java src\main\java | ForEach-Object { $_.FullName }
   javac -encoding UTF-8 -cp "lib/*" -d bin $files
   java -cp "bin;lib/*" main.Main
   ```
   *(En NetBeans: abrir proyecto con `pom.xml` y presionar `F6`).*
4. **Uso rápido:** Registrar emprendedor y empresa en **Mis empresas** -> validar los 4 documentos y generar expediente en **Trámites y Exp. Único** -> ejecutar la simulación SLA en **Seguimiento y SLA** -> emitir la liquidación y revisar gráficos 2D en **Reportes y Java 2D**.

*(Para mayor detalle consultar [MANUAL_DE_USUARIO_BUROK.docx](file:///Users/hectormurillo/Documents/proyectos%20ai/Burok/MANUAL_DE_USUARIO_BUROK.docx) y [MANUAL_TECNICO_BUROK.docx](file:///Users/hectormurillo/Documents/proyectos%20ai/Burok/MANUAL_TECNICO_BUROK.docx)).*

---

### 7.4 Evidencias de Prueba (Operaciones Correctas y Rechazadas)

| Caso | Tipo | Entrada / Acción | Resultado observado en el sistema |
| :--- | :--- | :--- | :--- |
| **P-01 Conexión JDBC** | Correcta | Arranque de `Main` con `sqlserver` en puerto `1433`. | Barra superior muestra `● Conectado`; carga `2` emprendedores, `3` empresas, `6` trámites y `3` expedientes. |
| **P-02 Registro + Undo** | Correcta | Registrar `EMP-003` y luego presionar `Deshacer (Undo)`. | Se inserta en SQL Server y al deshacer se elimina vía `Stack` sin errores. |
| **P-03 Simulación SLA** | Correcta | Simular `EXP-001` (`PYM-001`, Cat. 1) con `4/4` documentos validados. | Barra avanza 10 etapas (~5.8s); Alcaldía/MiAmbiente pasan a `SILENCIO_POSITIVO` y el expediente queda `APROBADO`. |
| **P-04 Liquidación válida** | Correcta | Emitir liquidación de `EXP-001` con pago `L. 12,000.00` (Total `L. 10,750.00`). | Guarda `LIQ-002` en SQL Server, calcula cambio `L. 1,250.00` y actualiza gráficos Java 2D. |
| **P-05 Doc. faltante** | Rechazada | Simular `EXP-002` (`PYM-002`) con solo `2/4` documentos validados. | Lanza `DocumentoFaltanteException` y bloquea el hilo mostrando los documentos pendientes en `JOptionPane`. |
| **P-06 Pago insuficiente** | Rechazada | Intentar liquidar con monto `L. 5,000.00` menor al total oficial. | Lanza `PresupuestoInsuficienteException` indicando el faltante exacto sin cerrar el programa. |
| **P-07 Código inexistente** | Rechazada | Buscar empresa `PYM-999` en el Panel principal. | Lanza `EmpresaNoEncontradaException` mostrando alerta controlada. |

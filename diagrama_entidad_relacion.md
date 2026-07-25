# Diagrama Entidad-Relación (DER) de MediRecord 🗄️📊

Este documento describe la estructura y diseño de la base de datos de **MediRecord** en formato de **Diagrama Entidad-Relación (DER)**. La base de datos está implementada utilizando SQLite como motor de persistencia relacional a través de Entity Framework Core.

---

## 1. Diagrama Entidad-Relación Visual (Formato Mermaid)

```mermaid
erDiagram
    %% ==========================================
    %% ENTIDADES Y ATRIBUTOS
    %% ==========================================
    USUARIOS {
        INTEGER Id PK "Autoincrement"
        TEXT Name "Not Null"
        TEXT Email "Not Null"
        TEXT Password "Not Null"
        TEXT Role "Not Null"
        TEXT ContactEmail "Null"
        TEXT LinkingCode "Null"
    }

    MEDICAMENTOS {
        INTEGER Id PK "Autoincrement"
        INTEGER UserId FK "Not Null - Cascade"
        TEXT Name "Not Null"
        TEXT Dosage "Not Null"
        TEXT Instructions "Null"
        TEXT Weekdays "Not Null"
        TEXT AlarmTime "Not Null"
        TEXT AlarmSound "Not Null"
    }

    DURACION_TOMAS {
        INTEGER Id PK "Autoincrement"
        INTEGER MedicineId FK "Not Null - Cascade"
        TEXT ScheduledTime "Not Null"
        INTEGER IsConfirmed "Not Null (0=Falso, 1=Verdadero)"
        TEXT ConfirmedTime "Null"
        INTEGER AlertSent "Not Null (0=Falso, 1=Verdadero)"
    }

    VINCULOS_FAMILIARES {
        INTEGER Id PK "Autoincrement"
        INTEGER PatientId FK "Not Null - Cascade"
        INTEGER RelativeId FK "Not Null - Cascade"
    }

    %% ==========================================
    %% RELACIONES
    %% ==========================================
    USUARIOS ||--o{ MEDICAMENTOS : "registra y posee"
    MEDICAMENTOS ||--o{ DURACION_TOMAS : "se divide en"
    USUARIOS ||--o{ VINCULOS_FAMILIARES : "es supervisado en (como Paciente)"
    USUARIOS ||--o{ VINCULOS_FAMILIARES : "supervisa en (como Familiar)"
```

---

## 2. Diccionario de Datos Detallado

### Tabla 1: `Users` (Usuarios)
Almacena la información de las cuentas del sistema, distinguiendo perfiles de pacientes y supervisores.

| Columna | Tipo de Datos | Restricción | Descripción |
| :--- | :--- | :--- | :--- |
| **`Id`** | `INTEGER` | `PRIMARY KEY`, `AUTOINCREMENT` | Identificador único secuencial del usuario. |
| **`Name`** | `TEXT` | `NOT NULL` | Nombre completo del usuario. |
| **`Email`** | `TEXT` | `NOT NULL` | Correo electrónico principal de acceso. |
| **`Password`** | `TEXT` | `NOT NULL` | Contraseña cifrada en texto plano. |
| **`Role`** | `TEXT` | `NOT NULL` | Rol asignado (`"AdultoMayor"` o `"Familiar"`). |
| **`ContactEmail`** | `TEXT` | `NULL` | Correo opcional de emergencias. |
| **`LinkingCode`** | `TEXT` | `NULL` | Código único de 6 dígitos autogenerado para pacientes (ej. `MR-123456`). |

---

### Tabla 2: `Medicines` (Medicamentos)
Almacena las especificaciones de cada tratamiento y medicina registrada.

| Columna | Tipo de Datos | Restricción | Descripción |
| :--- | :--- | :--- | :--- |
| **`Id`** | `INTEGER` | `PRIMARY KEY`, `AUTOINCREMENT` | Identificador único de la medicina. |
| **`UserId`** | `INTEGER` | `FOREIGN KEY` -> `Users(Id)` | Propietario de la medicina. Eliminación en cascada. |
| **`Name`** | `TEXT` | `NOT NULL` | Nombre comercial/genérico de la medicina. |
| **`Dosage`** | `TEXT` | `NOT NULL` | Cantidad/dosificación prescrita (ej. "1 pastilla"). |
| **`Instructions`** | `TEXT` | `NULL` | Indicaciones especiales de ingesta (ej. "En ayunas"). |
| **`Weekdays`** | `TEXT` | `NOT NULL` | Días programados de la semana (ej. `"1,3,5"`). |
| **`AlarmTime`** | `TEXT` | `NOT NULL` | Hora configurada para que suene la alarma (`HH:mm`). |
| **`AlarmSound`** | `TEXT` | `NOT NULL` | Nombre del archivo MP3 del sonido de alarma seleccionado. |

---

### Tabla 3: `DoseSchedules` (Agenda de Tomas)
Contiene las instancias específicas para cada fecha y hora de medicamento.

| Columna | Tipo de Datos | Restricción | Descripción |
| :--- | :--- | :--- | :--- |
| **`Id`** | `INTEGER` | `PRIMARY KEY`, `AUTOINCREMENT` | Identificador único de la toma. |
| **`MedicineId`** | `INTEGER` | `FOREIGN KEY` -> `Medicines(Id)` | Tratamiento al que pertenece la toma. Eliminación en cascada. |
| **`ScheduledTime`** | `TEXT` | `NOT NULL` | Fecha y hora exacta programada para la dosis (ISO-8601). |
| **`IsConfirmed`** | `INTEGER` | `NOT NULL` | Estado de la toma (`0` = Pendiente, `1` = Tomado). |
| **`ConfirmedTime`** | `TEXT` | `NULL` | Fecha y hora exacta de la confirmación por el usuario. |
| **`AlertSent`** | `INTEGER` | `NOT NULL` | Estado del aviso por retraso (`0` = No enviado, `1` = Enviado). |

---

### Tabla 4: `PatientRelativeLinks` (Vínculos de Supervisión)
Representa la relación de supervisión de muchos a muchos entre pacientes y familiares.

| Columna | Tipo de Datos | Restricción | Descripción |
| :--- | :--- | :--- | :--- |
| **`Id`** | `INTEGER` | `PRIMARY KEY`, `AUTOINCREMENT` | Identificador único del enlace de vinculación. |
| **`PatientId`** | `INTEGER` | `FOREIGN KEY` -> `Users(Id)` | ID del paciente supervisado (`AdultoMayor`). Eliminación en cascada. |
| **`RelativeId`** | `INTEGER` | `FOREIGN KEY` -> `Users(Id)` | ID del familiar supervisor (`Familiar`). Eliminación en cascada. |

---

## 3. Relaciones y Reglas del Modelo

1. **Usuario a Medicamentos (1:N):**
   * Un usuario de tipo `AdultoMayor` puede registrar **muchos** medicamentos.
   * Si el usuario es eliminado, todos sus medicamentos asociados se eliminan de manera automática mediante **Cascade Delete**.
2. **Medicamento a Tomas (1:N):**
   * Un medicamento genera **múltiples** tomas programadas en la agenda (`DoseSchedules`).
   * Al eliminar un medicamento, se barren todas sus tomas en cascada.
3. **Pacientes y Familiares (N:M):**
   * Se modela a través de la tabla asociativa `PatientRelativeLinks`.
   * Un paciente puede tener **muchos** familiares supervisores vinculados.
   * Un familiar puede tener **muchos** pacientes a su cargo.
   * Si se elimina el paciente o el familiar, el enlace intermedio se borra en cascada automáticamente.

# Diagrama de Clases de MediRecord 🏥💊

Este documento contiene el **Diagrama de Clases (UML)** completo del sistema **MediRecord** (.NET 8 C# + Entity Framework Core + SQLite + React Ionic).

---

## 1. Diagrama de Clases (UML / Mermaid)

```mermaid
classDiagram
    %% ==========================================
    %% MODELOS DE DOMINIO (ENTITY FRAMEWORK)
    %% ==========================================
    class User {
        +int Id
        +string Name
        +string Email
        +string Password
        +string Role
        +string? ContactEmail
        +string? LinkingCode
        +List~Medicine~ Medicines
        +List~PatientRelativeLink~ PatientLinks
        +List~PatientRelativeLink~ RelativeLinks
    }

    class Medicine {
        +int Id
        +int UserId
        +User? User
        +string Name
        +string Dosage
        +string Instructions
        +string Weekdays
        +string AlarmTime
        +string AlarmSound
        +List~DoseSchedule~ DoseSchedules
    }

    class DoseSchedule {
        +int Id
        +int MedicineId
        +Medicine? Medicine
        +DateTime ScheduledTime
        +bool IsConfirmed
        +DateTime? ConfirmedTime
        +bool AlertSent
    }

    class PatientRelativeLink {
        +int Id
        +int PatientId
        +User? Patient
        +int RelativeId
        +User? Relative
    }

    %% ==========================================
    %% CONTEXTO DE DATOS Y SERVICIOS BACKEND
    %% ==========================================
    class DataContext {
        +DbSet~User~ Users
        +DbSet~Medicine~ Medicines
        +DbSet~DoseSchedule~ DoseSchedules
        +DbSet~PatientRelativeLink~ PatientRelativeLinks
        #OnModelCreating(ModelBuilder)
    }

    class IEmailService {
        <<interface>>
        +SendEmailAsync(string to, string subject, string body) Task
    }

    class EmailService {
        -IConfiguration _config
        +SendEmailAsync(string to, string subject, string body) Task
    }

    class DoseAlertService {
        -IServiceScopeFactory _scopeFactory
        -ILogger~DoseAlertService~ _logger
        #ExecuteAsync(CancellationToken) Task
        -CheckPendingDosesAsync(CancellationToken) Task
    }

    %% ==========================================
    %% CONTROLADORES API REST
    %% ==========================================
    class AuthController {
        -DataContext _context
        +Register(UserDto) Task~IActionResult~
        +Login(LoginDto) Task~IActionResult~
        -GenerateLinkingCode() string
    }

    class MedicinesController {
        -DataContext _context
        +GetMedicines(int userId) Task~IActionResult~
        +Create(Medicine medicine) Task~IActionResult~
        +Delete(int id) Task~IActionResult~
        -GenerateDosesForMedicine(Medicine medicine) Task
    }

    class DosesController {
        -DataContext _context
        +GetTodayDoses(int userId) Task~IActionResult~
        +ConfirmDose(int id) Task~IActionResult~
    }

    class LinksController {
        -DataContext _context
        +LinkPatient(LinkRequestDto request) Task~IActionResult~
        +GetLinkedPatients(int relativeId) Task~IActionResult~
        +UnlinkPatient(int relativeId, int patientId) Task~IActionResult~
    }

    %% ==========================================
    %% CLIENTE Y COMPONENTES FRONTEND
    %% ==========================================
    class ApiService {
        +login(email, password) Task~User~
        +register(name, email, password, role, contactEmail) Task~User~
        +getMedicines(userId) Task~List~Medicine~~
        +createMedicine(medicine) Task~Medicine~
        +deleteMedicine(id) Task
        +getTodayDoses(userId) Task~List~DoseSchedule~~
        +confirmDose(doseId) Task
        +linkPatient(relativeId, code) Task
        +getLinkedPatients(relativeId) Task~List~User~~
        +unlinkPatient(relativeId, patientId) Task
    }

    class AlarmNotifier {
        -User? currentUser
        -DoseSchedule? activeAlarmDose
        -HTMLAudioElement? alarmAudioRef
        +checkDoses() Task
        +handleConfirmAlarm() Task
        +stopAudio() void
    }

    class RelativeAlertNotifier {
        -User? currentUser
        -Object? activeAlert
        -HTMLAudioElement? alertAudioRef
        +checkPatientDoses() Task
        +handleDismissAlert() void
    }

    %% ==========================================
    %% RELACIONES ENTRE CLASES
    %% ==========================================
    User "1" -- "*" Medicine : posee
    Medicine "1" -- "*" DoseSchedule : genera
    User "1" -- "*" PatientRelativeLink : es paciente en
    User "1" -- "*" PatientRelativeLink : es familiar en

    DataContext --> User : persiste
    DataContext --> Medicine : persiste
    DataContext --> DoseSchedule : persiste
    DataContext --> PatientRelativeLink : persiste

    AuthController --> DataContext : utiliza
    MedicinesController --> DataContext : utiliza
    DosesController --> DataContext : utiliza
    LinksController --> DataContext : utiliza

    DoseAlertService --> DataContext : consulta tomas vencidas
    DoseAlertService --> IEmailService : envía notificaciones
    EmailService ..|> IEmailService : implementa

    ApiService ..> AuthController : HTTP REST
    ApiService ..> MedicinesController : HTTP REST
    ApiService ..> DosesController : HTTP REST
    ApiService ..> LinksController : HTTP REST

    AlarmNotifier ..> ApiService : solicita dosis del día
    RelativeAlertNotifier ..> ApiService : solicita estado del paciente
```

---

## 2. Explicación de Componentes

### 👤 `User`
Contiene la información de autenticación y rol (`AdultoMayor` o `Familiar`). Los pacientes poseen un código de vinculación único `MR-XXXXXX` (`LinkingCode`).

### 💊 `Medicine`
Contiene los detalles de un tratamiento (nombre, dosis, horario `AlarmTime`, días seleccionados `Weekdays` y el archivo de sonido elegido `AlarmSound`).

### 📅 `DoseSchedule`
Representa cada toma generada en la agenda del paciente con su hora exacta `ScheduledTime`, si fue confirmada `IsConfirmed` y si ya se alertó al familiar `AlertSent`.

### 🔗 `PatientRelativeLink`
Tabla intermedia que relaciona a un `AdultoMayor` (`Patient`) con sus `Familiares` (`Relative`) vinculados por código.

---

## 3. Servicios y Controladores

- **`DoseAlertService`**: Servicio automático en segundo plano que revisa tomas con >4 min de retraso y dispara correos de aviso a los familiares vinculados.
- **`AlarmNotifier`**: Monitor web que enciende la alarma sonora y muestra el diálogo flotante en el teléfono/pantalla del paciente a la hora exacta.
- **`RelativeAlertNotifier`**: Monitor web que muestra la alerta roja y hace sonar una alarma en la pantalla del familiar si su paciente no confirma en 4-5 minutos.

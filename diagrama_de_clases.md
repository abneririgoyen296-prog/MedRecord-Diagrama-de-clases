# Diagrama de Clases de MediRecord🏥💊

Este documento contiene el **Diagrama de Clases UML** traducido completamente al **español** para el sistema **MediRecord** (.NET 8 C# + Entity Framework Core + SQLite + React Ionic).

---

## 1. Diagrama de Clases UML (Formato Visual Mermaid)

```mermaid
classDiagram
    %% ==========================================
    %% MODELOS DE DOMINIO Y DATOS
    %% ==========================================
    class Usuario {
        +int Id
        +string Nombre
        +string Correo
        +string Contraseña
        +string Rol
        +string? CorreoContacto
        +string? CodigoVinculacion
        +Lista~Medicamento~ Medicamentos
        +Lista~VinculoPacienteFamiliar~ EnlacesComoPaciente
        +Lista~VinculoPacienteFamiliar~ EnlacesComoFamiliar
    }

    class Medicamento {
        +int Id
        +int IdUsuario
        +Usuario? Usuario
        +string Nombre
        +string Dosis
        +string Indicaciones
        +string DiasSemana
        +string HoraAlarma
        +string SonidoAlarma
        +Lista~AgendaDeTomas~ AgendaDeTomas
    }

    class AgendaDeTomas {
        +int Id
        +int IdMedicamento
        +Medicamento? Medicamento
        +FechaHora HoraProgramada
        +bool EstaConfirmado
        +FechaHora? HoraConfirmacion
        +bool AlertaEnviada
    }

    class VinculoPacienteFamiliar {
        +int Id
        +int IdPaciente
        +Usuario? Paciente
        +int IdFamiliar
        +Usuario? Familiar
    }

    %% ==========================================
    %% PERSISTENCIA Y SERVICIOS DEL BACKEND
    %% ==========================================
    class ContextoDeDatos {
        +Conjunto~Usuario~ Usuarios
        +Conjunto~Medicamento~ Medicamentos
        +Conjunto~AgendaDeTomas~ AgendaDeTomas
        +Conjunto~VinculoPacienteFamiliar~ VinculosPacienteFamiliar
        #AlCrearModelo(ConstructorModelo)
    }

    class InterfazServicioCorreo {
        <<interface>>
        +EnviarCorreoAsync(destino, asunto, cuerpo) Tarea
    }

    class ServicioCorreo {
        -Configuracion _configuracion
        +EnviarCorreoAsync(destino, asunto, cuerpo) Tarea
    }

    class ServicioAlertasDosis {
        -FabricaAmbitores _fabricaAmbitores
        -RegistradorLog _registrador
        #EjecutarAsync(TokenCancelacion) Tarea
        -VerificarDosisPendientesAsync(TokenCancelacion) Tarea
    }

    %% ==========================================
    %% CONTROLADORES DE LA API REST (.NET)
    %% ==========================================
    class ControladorAutenticacion {
        -ContextoDeDatos _contexto
        +Registrar(DatosRegistro) Tarea~ResultadoAccion~
        +IniciarSesion(DatosLogin) Tarea~ResultadoAccion~
        -GenerarCodigoVinculacion() string
    }

    class ControladorMedicamentos {
        -ContextoDeDatos _contexto
        +ObtenerMedicamentos(idUsuario) Tarea~ResultadoAccion~
        +CrearMedicamento(medicamento) Tarea~ResultadoAccion~
        +EliminarMedicamento(id) Tarea~ResultadoAccion~
        -GenerarTomasParaMedicamento(medicamento) Tarea
    }

    class ControladorDosis {
        -ContextoDeDatos _contexto
        +ObtenerDosisDeHoy(idUsuario) Tarea~ResultadoAccion~
        +ConfirmarToma(idDosis) Tarea~ResultadoAccion~
    }

    class ControladorVinculaciones {
        -ContextoDeDatos _contexto
        +VincularPaciente(solicitud) Tarea~ResultadoAccion~
        +ObtenerPacientesVinculados(idFamiliar) Tarea~ResultadoAccion~
        +DesvincularPaciente(idFamiliar, idPaciente) Tarea~ResultadoAccion~
    }

    %% ==========================================
    %% CLIENTE Y MONITORES DEL FRONTEND (REACT / IONIC)
    %% ==========================================
    class ServicioApiCliente {
        +iniciarSesion(correo, contraseña) Tarea~Usuario~
        +registrar(nombre, correo, contraseña, rol, correoContacto) Tarea~Usuario~
        +obtenerMedicamentos(idUsuario) Tarea~Lista~Medicamento~~
        +crearMedicamento(medicamento) Tarea~Medicamento~
        +eliminarMedicamento(id) Tarea
        +obtenerDosisDeHoy(idUsuario) Tarea~Lista~AgendaDeTomas~~
        +confirmarToma(idDosis) Tarea
        +vincularPaciente(idFamiliar, codigo) Tarea
        +obtenerPacientesVinculados(idFamiliar) Tarea~Lista~Usuario~~
        +desvincularPaciente(idFamiliar, idPaciente) Tarea
    }

    class NotificadorAlarmaPaciente {
        -Usuario? usuarioActual
        -AgendaDeTomas? dosisAlarmaActiva
        -ElementoAudioHTML? referenciaAudio
        +verificarDosis() Tarea
        +confirmarAlarma() Tarea
        +detenerAudio() vacio
    }

    class NotificadorAlertaFamiliar {
        -Usuario? usuarioActual
        -Objeto? alertaActiva
        -ElementoAudioHTML? referenciaAudio
        +verificarDosisDePacientes() Tarea
        +cerrarAlerta() vacio
    }

    %% ==========================================
    %% RELACIONES ENTRE LAS CLASES
    %% ==========================================
    Usuario "1" -- "*" Medicamento : posee
    Medicamento "1" -- "*" AgendaDeTomas : programa
    Usuario "1" -- "*" VinculoPacienteFamiliar : es paciente en
    Usuario "1" -- "*" VinculoPacienteFamiliar : es familiar en

    ContextoDeDatos --> Usuario : persiste
    ContextoDeDatos --> Medicamento : persiste
    ContextoDeDatos --> AgendaDeTomas : persiste
    ContextoDeDatos --> VinculoPacienteFamiliar : persiste

    ControladorAutenticacion --> ContextoDeDatos : utiliza
    ControladorMedicamentos --> ContextoDeDatos : utiliza
    ControladorDosis --> ContextoDeDatos : utiliza
    ControladorVinculaciones --> ContextoDeDatos : utiliza

    ServicioAlertasDosis --> ContextoDeDatos : consulta tomas retrasadas
    ServicioAlertasDosis --> InterfazServicioCorreo : despacha alertas
    ServicioCorreo ..|> InterfazServicioCorreo : implementa

    ServicioApiCliente ..> ControladorAutenticacion : peticiones HTTP REST
    ServicioApiCliente ..> ControladorMedicamentos : peticiones HTTP REST
    ServicioApiCliente ..> ControladorDosis : peticiones HTTP REST
    ServicioApiCliente ..> ControladorVinculaciones : peticiones HTTP REST

    NotificadorAlarmaPaciente ..> ServicioApiCliente : consulta dosis diarias
    NotificadorAlertaFamiliar ..> ServicioApiCliente : monitorea pacientes a cargo
```

---

## 2. Descripción de las Clases y Modelos en Español

### 👤 `Usuario`
Representa la cuenta de un usuario en el sistema.
- **`Rol`**: Define los permisos y funciones (`"AdultoMayor"` para paciente o `"Familiar"` para el supervisor).
- **`CodigoVinculacion`**: Código único de 6 dígitos autogenerado (ej. `MR-123456`) que el paciente comparte para ser supervisado.
- **`CorreoContacto`**: Correo electrónico secundario de respaldo.

### 💊 `Medicamento`
Define el tratamiento médico prescrito para un usuario.
- **`DiasSemana`**: Cadena con los días programados (ej. `"1,3,5"` donde 1 = Lunes, 7 = Domingo).
- **`HoraAlarma`**: Hora fija diaria de la toma en formato de 24 horas (`HH:mm`).
- **`SonidoAlarma`**: Nombre del archivo de audio seleccionado (`digital-alarm.mp3` o `ringtone-gentle.mp3`).

### 📅 `AgendaDeTomas`
Instancia diaria individual de cada dosis programada.
- **`HoraProgramada`**: Fecha y hora exacta de la toma.
- **`EstaConfirmado`**: Verdadero si el paciente presionó el botón "Confirmar Toma".
- **`AlertaEnviada`**: Evita notificaciones de correo repetidas tras superar los 4 minutos de retraso.

### 🔗 `VinculoPacienteFamiliar`
Tabla de asociación que enlaza a un **Paciente** con uno o múltiples **Familiares**.

---

## 3. Componentes Backend y Controladores API

- **`ContextoDeDatos`**: Gestiona las operaciones de lectura y escritura en la base de datos SQLite con Entity Framework Core.
- **`ControladorAutenticacion`**: Maneja el registro con generación de código único y el inicio de sesión.
- **`ControladorMedicamentos`**: Crea, lista y elimina medicamentos, autogenerando las tomas diarias para la semana.
- **`ControladorDosis`**: Devuelve las tomas del día y procesa las confirmaciones del paciente.
- **`ControladorVinculaciones`**: Permite al familiar vincular pacientes ingresando su código `MR-XXXXXX`.
- **`ServicioAlertasDosis`**: Servicio automático de fondo que revisa retrasos > 4 min y despacha correos a los familiares.

---

## 4. Componentes Frontend (Aplicación Web/Móvil)

- **`ServicioApiCliente`**: Cliente REST en TypeScript que realiza las peticiones hacia el backend C#.
- **`NotificadorAlarmaPaciente`**: Monitor activo que a la hora exacta hace sonar la alarma elegida en la cuenta del paciente y le muestra el cuadro emergente para confirmar.
- **`NotificadorAlertaFamiliar`**: Monitor activo en la cuenta del supervisor que hace sonar una alarma sonora y muestra una tarjeta roja si su paciente lleva más de 4-5 minutos sin confirmar su medicina.

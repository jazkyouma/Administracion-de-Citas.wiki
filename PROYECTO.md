### Diagrama de Flujo 
![](https://ibb.co/RmXtfjd)



### Clases

**Clase Doctor**
Propósito: Representa a un doctor en el sistema.

Variables:
- String id: Identificador del doctor.
- String nombre: Nombre completo del doctor.
- String especialidad: Especialidad del doctor.

Métodos principales:
- Doctor(String id, String nombre, String especialidad): Constructor.
- String getId(): Devuelve el identificador.
- String getNombre(): Devuelve el nombre.
- String getEspecialidad(): Devuelve la especialidad.

**Clase Paciente**
Propósito: Representa a un paciente en el sistema.

Variables:
- String id: Identificador del paciente.
- String nombre: Nombre completo del paciente.

Métodos principales:
- Paciente(String id, String nombre): Constructor.
- String getId(): Devuelve el identificador.
- String getNombre(): Devuelve el nombre.

**Clase Cita**
Propósito: Representa una cita médica.

Variables:
- String id: Identificador de la cita.
- String fechaHora: Fecha y hora de la cita.
- String motivo: Motivo de la cita.
- Doctor doctor: Doctor asignado.
- Paciente paciente: Paciente asignado.

Métodos principales:
- Cita(String id, String fechaHora, String motivo, Doctor doctor, Paciente paciente): Constructor.
- String getId(): Devuelve el identificador.
- String getFechaHora(): Devuelve la fecha y hora.
- String getMotivo(): Devuelve el motivo.

**Clase SistemaCitas**
Propósito: Clase principal que gestiona el sistema de citas.

Variables:
- List<Doctor> doctores: Lista de doctores.
- List<Paciente> pacientes: Lista de pacientes.
- List<Cita> citas: Lista de citas.

Métodos principales:
- void agregarDoctor(Doctor doctor): Agrega un doctor.
- void agregarPaciente(Paciente paciente): Agrega un paciente.
- void crearCita(Cita cita): Crea una nueva cita.
- void mostrarCitas(): Muestra las citas.
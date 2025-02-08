**Programa que simulará un sistema de administración de citas para un consultorio clínico. **

### Instalación y Configuración

1. Requisitos Previos
- Java Development Kit (JDK) 8 o superior.
- Sistema operativo Windows, Linux o macOS.
- Consola de comandos o terminal.

2. Pasos de Instalación

- Descarga del proyecto:
  Clona el repositorio de GitHub: git clone https://github.com/tu_usuario/nombre_repositorio.git

- Compilación:
  Navega al directorio del proyecto: cd nombre_repositorio

- Compila el código fuente: javac SistemaCitas.java

- Creación del JAR ejecutable:
  Empaqueta el archivo JAR: jar -cvfe SistemaCitas.jar SistemaCitas SistemaCitas.class

3. Configuración de la base de datos:

- Crea la carpeta db dentro del proyecto.
  Asegúrate de que esta carpeta contenga un archivo .gitignore con el siguiente contenido para evitar subir los archivos de datos al repositorio: *.csv

### Uso del Programa

1. Inicio
- Ejecuta el programa con el siguiente comando: java -jar SistemaCitas.jar

2. Opciones del Menú
- Agregar Doctor: Introduce el identificador, nombre y especialidad del doctor.
- Agregar Paciente: Introduce el identificador y nombre del paciente.
- Crear Cita: Introduce el identificador, fecha y hora, motivo de la cita, y selecciona el doctor y paciente correspondientes.
- Guardar Datos: Guarda la información de doctores, pacientes y citas en archivos CSV.
- Mostrar Citas: Visualiza todas las citas registradas.
- Salir: Finaliza el programa.

### Seguridad
El programa cuenta con un sistema de autenticación para administradores. Introduce el ID de administrador y la contraseña correspondiente para acceder.

1. Validaciones
- Si faltan archivos de datos en la carpeta db, el programa los regenerará automáticamente.

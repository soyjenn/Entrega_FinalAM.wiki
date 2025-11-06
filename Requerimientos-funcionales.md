1. **Registro de usuario:**  
   La aplicación debe permitir que los usuarios se registren ingresando su documento, nombre, apellido y fecha de nacimiento.

2. **Inicio de sesión:**  
   La aplicación debe permitir a los usuarios iniciar sesión con sus credenciales registradas y al administrador con un ID predeterminado.

3. **Gestión de mascotas:**  
   La aplicación debe permitir al cliente registrar una sola mascota por reserva especificando su nombre, edad, tamaño y tipo de manejo (agresivo, tranquilo u otro).

4. **Consulta de servicios:**  
   La aplicación debe permitir al cliente visualizar los servicios disponibles organizados en paquetes (Paquete 1, Paquete 2, Paquete 3, vacunas, chequeo de rutina).

5. **Agendamiento de citas:**  
   La aplicación debe permitir agendar citas para los servicios disponibles, verificando que:  
   - La fecha sea futura.  
   - Se agende con al menos 2 horas de anticipación si es el mismo día.  
   - No exceda los 3 cupos por servicio, hora y día.  
   - La hora seleccionada esté dentro del horario de atención (8:00 a.m. a 6:00 p.m.).

6. **Duración de las citas según el paquete:**  
   La aplicación debe asignar automáticamente la duración de la cita según el servicio seleccionado:  
   - Paquete 1 y 2: 40 minutos.  
   - Paquete 3: 60 minutos.
   - Vacunas: 20 minutos estimados
.  - Chequeo de rutina: 20 minutos

7. **Cancelación de citas:**  
   La aplicación debe permitir que tanto el cliente como el administrador cancelen una cita con mínimo 4 horas de anticipación.

8. **Visualización de citas:**  
   La aplicación debe permitir al cliente visualizar el historial de citas pasadas y las próximas citas programadas.

9. **Visualización del horario por el administrador:**  
   La aplicación debe permitir al administrador consultar el horario completo de las citas agendadas.

10. **Mensajes de confirmación y error:**  
    La aplicación debe mostrar un **mensaje de confirmación** al agendar correctamente una cita y un **mensaje de rechazo** si ocurre algún error o se incumple una condición. Incluyendo en el área de registro de usuario e inicio de sesión.

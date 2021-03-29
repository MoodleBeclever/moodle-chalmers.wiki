# Chalmers
## Introducción
Informe que permite una visión global de las tareas y los cuestionarios programados durante el mes y el impacto a nivel de usuarios que tendrá en la plataforma.

## Tareas y cuestionarios del mes
En esta primera gráfica se ve de forma general los cuestionarios y tareas programados para los próximos 30 días.

## Impacto de usuarios
En la segunda gráfica se pueden apreciar el impacto de usuarios que habrá en intervalos de treinta minutos a causa de los cuestionarios y tareas programados para el día. Por defecto al entrar en el informe se muestran el impacto de usuarios en el día actual.

### ¿Cómo calcula los usuarios?
* En este conteo de usuarios solo se tienen cuenta a los alumnos del curso, es decir, usuarios con rol de estudiante. 
* No tiene en cuenta los grupos del curso, por lo que si el cuestionario o tarea es solo para un grupo dentro del curso el informe contará a todos los alumnos.
* Si en un mismo intervalo coincidieran varias tareas o cuestionarios del mismo curso el informe solo contabiliza a los alumnos del curso una vez.

**Ejemplo**, tenemos 5 cuestionarios en el curso (uno para cada grupo del curso, 15 alumnos por grupo) y van a realizarse todos entre las 10.00 y las 10.15. El informe contará 75 alumnos y no 375.

Esta grafica dispone de un formulario donde seleccionar el día que va a mostrar.

## Tabla - tareas y cuestionarios
Se trata de una tabla descargable que contiene la información de todas las tareas y cuestionarios de la plataforma para los próximos 30 días.
	### ¿Qué información contiene?
		* Cuestionario/tarea: estas columnas cuentan con un enlace directo a la actividad.
		* Nombre completo del curso: cuenta con un enlace directo al curso al que pertenece la actividad.
		* Docentes: lista los emails de todos los usuarios con rol profesor.
		* Fecha inicio/fin: fechas en la que está programada el inicio y el fin de la actividad.
		* Número de estudiantes: conteo de alumnos que participan en el curso y por tanto participan en la actividad.
		* Tiempo límite: duración estimada de los cuestionarios siempre y cuando se establezca en la configuración del mismo.
	
## Configuración
Este informe cuenta con un sistema de alertas configurable, estas son las opciones:
	* Numero de usuario: El número de usuarios total en un intervalo a partir del cual se requiere de una alerta.
	* Días de alerta: margen de días de margen para recibir la alerta respecto al inicio de la tarea/cuestionario.
	* Días de reaviso: días de margen para recibir el segundo aviso en caso de que se siga dando el pico de usuarios.

El reaviso se puede desactivar indicando un 0 en su campo de configuración.

## Alertas
Se tratan de notificaciones a los Gestores y administradores de la plataforma que indican los posibles picos de usuarios resultante de los cuestionarios y/o tareas simultáneos.
	### ¿Qué información da?
		* Por un lado la alerta indica el día, hora y cantidad de usuarios del pico detectado.
		* Debajo se mostrará desglosado que actividades componen dicho pico junto con su enlace, el enlace a su curso y la cantidad de usuarios que aporta al pico.
		* Al final del mensaje (en caso de tener activo el reaviso) se mostrará el apartado indicando picos que no han sido solucionados.


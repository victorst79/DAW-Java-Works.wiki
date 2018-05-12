<img src="https://raw.githubusercontent.com/victorst79/DAW-Java-Works/master/img/pract11.png">

-  Inicialmente se cargará en el jComboBoxCursos todos los cursos y en el jComboBoxEvaluacion todas las posibles evaluaciones (Evaluacion 1,  Evaluacion 2, Evaluacion 3, Evaluacion Final). Cada vez que se seleccione un nuevo curso deberá actualizar el jComboBoxAsignatura con las asignaturas de ese curso.

-  Cuando se pulse Aplicar se visualizará en el jListAlumnosCandidatos todos los alumnos del curso seleccionado.

-  Con el botón » se pasará el alumno seleccionado del jListAlumnosCandidatos al jListAlumnosSeleccionados y con el botón « al contrario, controlando los posibles errores.

-  Con el botón >| se pasarán todos los alumnos del jListAlumnosCandidatos al jListAlumnosSeleccionados y con el botón |< al contrario.


-  Cuando se pulse Evaluar deberá actualizar el jTable modificando el título de la 2ª columna con el nombre de la asignatura seleccionada. Igualmente deberá visualizar en el jTable todos los alumnos seleccionados, eliminándolos del jListAlumnosCandidatos. Si el alumno está evaluado en esa asignatura y evaluación mostrará la nota que tenga, dando opción a modificarla. En caso contrario mostrará el número 0, dándonos opción a introducir una nota. 

-  Cuando se pulse Procesar deberá grabar, correctamente, todas las notas del jTable en la B.D. Alumnos. Para ello deberemos tener en cuenta si se trata de un alta o de una modificación.
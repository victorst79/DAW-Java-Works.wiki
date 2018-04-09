<img src="https://raw.githubusercontent.com/victorst79/DAW-Java-Works/master/img/practAgenda.png">

Usando modelo, vista, controlador. Y basandose en la interfaz de la Practica 7, desarrollar una aplicacion que muestre, modifique y elimine contactos en una agenda.

Dentro de la carpeta del proyecto añadir [SQLite](https://sqlite.org/index.html) para trabajar sobre la base de datos del proyecto.

La base de datos necesaria es _Agenda.s3db_ , con la siguiente estructura:

<table>
	<tr>
		<td>nombre</td>
		<td>direccion</td>
		<td>localidad</td>
		<td>telefono</td>
		<td>correo</td>
		<td>edad</td>
	</tr>
	<tr>
		<td>VARCHAR(50)</td>
		<td>VARCHAR(50)</td>
		<td>VARCHAR(50)</td>
		<td>VARCHAR(50)</td>
		<td>VARCHAR(50)</td>
		<td>INT</td>
	</tr>
</table>
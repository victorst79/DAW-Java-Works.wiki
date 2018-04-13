## TABLA COCHES
<table>
	<tr>
		<td>codigo</td>
		<td>nif</td>
		<td>nombre</td>
		<td>direccion</td>
		<td>matricula</td>
		<td>coche</td>
	</tr>
	<tr>
		<td>VARCHAR(5)</td>
		<td>VARCHAR(9)</td>
		<td>VARCHAR(30)</td>
		<td>VARCHAR(15)</td>
		<td>VARCHAR(7)</td>
		<td>VARCAHAR(15)</td>
	</tr>
</table>

## TABLA INFRACCIONES

<table>
	<tr>
		<td>codigoInfraccion</td>
		<td>infraccion</td>
		<td>penalizacion</td>
	</tr>
	<tr>
		<td>VARCHAR(3)</td>
		<td>VARCHAR(30)</td>
		<td>INT</td>
	</tr>
</table>

## TABLAS MULTAS

<table>
	<tr>
		<td>codigoCoche</td>
		<td>codigoInfraccion</td>
		<td>fecha</td>
	</tr>
	<tr>
		<td>VARCHAR(5)</td>
		<td>VARCHAR(3)</td>
		<td>VARCHAR(10)</td>
	</tr>
</table>

Diseñar la siguiente interfaz:

<img src="https://raw.githubusercontent.com/victorst79/DAW-Java-Works/master/img/pract8.png">

- Cuando se abre el formulario debe rellenar el jComboBox con todos los nombres
de los conductores y visualizar en el jPanel los datos del coche del conductor
inicialmente seleccionado.
- Cada vez que se seleccione un nuevo conductor, en el jComboBox, debe
visualizar en el jPanel los datos de su coche.
- Cuando se pulse el botón Consultar debe visualizar en el jTable las infracciones
cometidas por el conductor seleccionado, junto con las fechas y penalizaciones de
las mismas.
- Cuando se pulse el botón Salir, debe cerrar el formulario.
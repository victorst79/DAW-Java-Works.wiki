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
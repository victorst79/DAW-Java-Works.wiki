### Jornadas

<table>
	<tr>
		<td>jornada</td>
		<td>fecha</td>
	</tr>
	<tr>
		<td>texto(3)</td>
		<td>texto(10)</td>
	</tr>
</table>

### Partidos 

<table>
	<tr>
		<td>jornada</td>
		<td>codigoPartido</td>
		<td>codigoEquipo1</td>
		<td>codigoEquipo2</td>
	</tr>
	<tr>
		<td>texto(3)</td>
		<td>texto(2)</td>
		<td>texto(4)</td>
		<td>texto(4)</td>
	</tr>
</table>

### Puntuaciones
<table>
	<tr>
		<td>codigoJornada</td>
		<td>codigoPartido</td>
		<td>codigoEquipo</td>
		<td>intentos1</td>
		<td>canastas1</td>
		<td>intentos2</td>
		<td>canastas2</td>
		<td>intentos3</td>
		<td>canastas3</td>
	</tr>
	<tr>
		<td>texto(3)</td>
		<td>texto(2)</td>
		<td>texto(4)</td>
		<td>int</td>
		<td>int</td>
		<td>int</td>
		<td>int</td>
		<td>int</td>
		<td>int</td>
	</tr>
</table>

### Equipos

<table>
	<tr>
		<td>id</td>
		<td>codigoEquipo</td>
		<td>nombre</td>
	</tr>
	<tr>
		<td>int</td>
		<td>texto(3)</td>
		<td>texto</td>
	</tr>
</table>

Con la siguiente interfaz la aplicacion debe:

<img src="https://raw.githubusercontent.com/victorst79/DAW-Java-Works/master/img/pract10.png">


- Inicialmente debe cargar en los _jComboBoxJornada_ y _jComboBoxPartido_ , todos las jornadas y todos los partidos respectivamente.
- Cada vez que se seleccione un nuevo ítem, bien en el _jComboBoxJornada_ o en el _jComboBoxPartido_, se debe visualizar en el _jPanel_ “Datos partido” la fecha, el nombre del equipo local y el del equipo visitante. Igualmente debe visualizar
en el _jTable_ correspondiente, el porcentaje de canastas de 1, canastas de 2 y canastas de 3, de cada uno de los equipos.
- Cuando se pulse el botón Salir debe cerrar la ventana y devolver el control al S.O.
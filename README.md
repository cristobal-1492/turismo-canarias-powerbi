# \# Turismo en Canarias



Dashboard en Power BI sobre el turismo en Canarias con datos oficiales del ISTAC





\## Preguntas que quiero responder



1. ¿Cuál es la isla que más llegadas tiene en 2025, cuál es el país que más aporta esas llegadas?

2\. ¿Cuál es la variación de llegadas de personas a la isla de Gran Canaria entre los años 2022, 2023 y 2024?







\## Datos



* \*\*llegadas\_turistas.xlsx\*\*: Llegada del turismo a las islas Canarias desde el 2022 al 2026 y su procedencia.

&#x20;

* \*\*gasto\_turistico.xlsx\*\*: Gasto del turismo en Canarias. Pendiente de analizar.





\## Limpieza de Datos

1. Se han eliminado tanto las filas superiores y inferiores que tenían datos que no hacían falta.

2\. Se ha transpuesto la tabla , de filas a columnas y viceversa.

3\. Se ha hecho un rellenado hacia abajo en la columna lugar de residencia para completar las celdas.

4\. Se ha combinado las columnas de  lugar de residencia con el tipo de turista.

5\. Usamos la primera fila como encabezados.

6\. Se le cambia el nombre a los columnas, Isla, Mes y Medida.

7\. Dinamización anulada de otras columnas.

8\. Se ha vuelto a dividir las columnas combinadas.

9\. Se cambia las celdas en blanco por null para poder hacer un relleno hacia abajo.

10\. Se hace los rellenos hacia abajo de las columnas Isla y de Mes.

11\. Se convierte la columna Mes a tipo fecha.

12\. Se ha creado una columna con los años para facilitar el filtrado.





\## Notas y limitaciones de los datos

* Hay 2909 celdas vacías en el origen, que al convertirse en filas desaparecen.
* 2026 solo llega hasta septiembre, así que no es comparable con los años completos.



Fuente: Instituto Canario de Estadística (ISTAC).




# \# Turismo en Canarias



Dashboard en Power BI sobre el turismo en Canarias con datos oficiales del ISTAC





\## Preguntas que quiero responder



1. ¿Cuál es la isla que más llegadas tiene en 2025, cuál es el país que más aporta esas llegadas?

&#x20;   Resultados y conclusiones

&#x20;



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

13\. Se realiza filtro en la columna medidas de turistas y variación anual para quedarnos solo con las dos medidas en personas y descartar las otras tres, que eran porcentajes o variaciones mensuales.

15\. Se aplica filtro en la columna tipo de turista y se deja solo turista ya que es la suma de turistas principales y secundarios.

16\. Se crea una columna adicional con diferentes tipo de niveles.

17\. Se le cambia el nombre a la columna adicional (Tipo de origen)

18\. Se elimina la columna tipo de turista ya que todos sus datos después del filtrado eran el mismo (Turista)



\## Notas y limitaciones de los datos

* Hay 2909 celdas vacías en el origen, que al convertirse en filas desaparecen.
* 2026 solo llega hasta septiembre, así que no es comparable con los años completos.
* Se usa el tipo turista para contar las llegadas a cada isla. No se deben sumar las islas entre sí para sacar el total de Canarias, porque quien visita dos islas cuenta en las dos.





\## Resultados y conclusiones



* La isla que más llegadas tiene en el año 2025 es Tenerife con 7.561.659 y el país que más aporta a Tenerife es Reino Unido con 2.768.035. Para la isla con más llegada uno el filtro de Total de origen, y para el país uso el de tipo de origen Países. Y los dos con la medida Turista.

![Gráficos de las isla que más llegadas tiene en el año 2025 y el país que más aporta las llegadas](docs/llegadas.png)



* La variación en la isla de Gran Canaria en el año 2022 es de 2.078.535 aumento de personas con  diferencia a 2021, en el año 2023 es de 472.628 aumento de personas con  diferencia a  2022 y en 2024 es de 375.528 aumento personas con diferencia a 2023. Vemos que en 2022  el aumento es mucho mayor porque en 2021 estaban las restricciones por el covid 19 y 2023 y 2024 el aumento es menor , las llegadas siguen creciendo pero más despacio. Se han usado 3 filtros de pagina que son isla para Gran Canaria, medida para Turistas. Variación anual y tipo de origen para Total y por ultimo un segmentador de los años para poder seleccionar los años correspondientes.

![Gráfico de la variación en la isla de Gran Canaria](docs/variacion-anual.png)



Fuente: Instituto Canario de Estadística (ISTAC).


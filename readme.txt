elaborado por : Juan Puentes

pasos usados para desarrollar el ejercicio:

Estructura del proyecto:

Prueba_performance
│
├── data
│   └── users.csv
│
├── jmeter
│   └── Ejercicio_1_HTTP.jmx
│
├── reportCSV
│
├── reportHTML
│
├── aggregate.csv
│
├── readme.txt
│
├── conclusiones.txt
│
└── curl.txt

Donde:

1-la carpeta data contiene :  el archivo con los datos de entrada solicitados
2-la carpeta jmeter contiene: el test plan a cargar en jmeter
3-la carpeta reporteCSV contiene: el reporte de ejecucion del ejercicio
4-la carpeta reporteHTML contiene: el reporte gerencial en HTML generado por jmeter 
5- El archivo aggregate.csv que se genero como evidencia de ejecucion
6- El archivo conclusiones con el analisis del ejercicio
7- El archivo readme actual como guia de ejecucion


Pasos para ejecuctar prueba/ejercicio

1-Decarga del reporsitorio Github mencionado

2- Instalacion de Jmeter

Requisitos
 * PC windows 10 o superior
 * se uso java 8 o version superior (Descargar desde web oficial: https://www.java.com/es/download/manual.jsp )
 * Apache Jmeter version apache-jmeter-5.6.3 (Decargar desde web oficial https://jmeter.apache.org/download_jmeter.cgi)


3- Ejecucion de Jmeter

una vez descargada la herramienta JMETER en la carpeta de apache-jmeter-5.6.3 ir a la ruta: bin/jmeter.bat, dar doble clic

3- Importar el archivo de ejecucion a JMETER

una vez decargado el poryecto (github) del menu de JMETER seleccionar opcion menu :Open/abrir
seleccionar el archivo de la capeta JMETER -> Ejercicio_1_HTTP.jmx

4- Ejecutar con Jmeter

Una vez importado el archivo Ejercicio_1_HTTP.jmx puede ejecutar el test plan con start/arrancar

NOTA: el archivo Ejercicio_1_HTTP.jmx ya contiene toda la parametrizacion del ejercicio

5- Opcional ejecutar desde consola CMD

Abrir un CMD (windows)

ir  ruta carpeta bin de jmeter : apache-jmeter-5.6.3\bin>

jmeter -n -t <ruta ejercicio: Ejercicio_1_HTTP.jmx> -l <ruta reporte csv: reportCSV> -e -o <ruta carpeta: reportHTML>

6- Abrir reporte

reportHTML/index.html







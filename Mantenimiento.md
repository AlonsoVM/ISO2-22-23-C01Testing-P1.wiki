# **Estado inicial tras la ejecución de PMD/Findbugs**

Tras realizar la ejecución de los plugins sobre el proyecto, obtenemos los informes generados por estos. Así, según PMD, los errores a mejorar del código serían los siguientes:

_Clase calculoBisiesto_

* El nombre de la clase ISO_C01_G01.YearBisiesto.calculoBisiesto no comienza con una letra mayúscula

_Clase fechaP_ 

* El nombre de la clase ISO_C01_G01.YearBisiesto.fechaP no comienza con una letra mayúscula

Según FindBugs, indica 2 bugs donde ambos sobre el mismo problema. Los errores a mejorar del código serían los siguientes:

> los nombres de las clases deben comenzar con una letra mayúscula (NM_CLASS_NAMING_CONVENTION)
Los nombres de las clases deben ser sustantivos, en mayúsculas y minúsculas, con la primera letra de cada palabra interna en mayúscula. Trate de mantener los nombres de sus clases simples y descriptivos. Use palabras completas, evite acrónimos y abreviaturas (a menos que la abreviatura se use mucho más que la forma larga, como URL o HTML).

## Informe de diagnóstico
### Estudio de los posibles cambios
Los posibles cambios al sistema para solucionar los problemas detectados anteriormente con los plugins serían los siguientes: **PC:**Posible cambio.

* PC1 - En el método _comprobarDatos_ de la clase _calculoBisiesto_, donde teníamos un return por cada if, se puede crear una variable de tipo String, que sea a lo que se asigna el valor de salida y al final del método, un único return que devuelva esa variable.

* PC2 - En la clase **calculoBisiesto** el nombre tiene similitud con uno de los métodos: _comprobarBisiesto_. La clase principal se puede llamar de otra forma como por ejemplo: **BuscadorFechasBisiestos.**

Con estos cambios se satisfarían todos los criterios propuestos por PMD/Findbugs para mejorar el código.

### Análisis de viabilidad
Para cada cambio, la viabilidad será diferente, por lo que analizaremos estos de forma individual:

* PC1: Para realizar este cambio, supondría la creación de una nueva variable y la sustitución de todos los return por una asignación de el valor deseado a esta. Además, es sencillo de implementar por lo que es viable, ya que cambiaría el funcionamiento del programa pero no el resultado con un esfuerzo pequeño.

* PC2: Para realizar este cambio, tendríamos que cambiar el nombre de la clase principal. No es un cambio que suponga gran esfuerzo, por lo que es viable.

En resumen, los dos cambios propuestos son viables, por lo que se realizarán en su totalidad. El orden se define en las secciones siguientes.

### Criterio de prioridad
El criterio de prioridad se ha organizado de acuerdo al nivel de esfuerzo de solución del error. Por ello, se producirán primero aquellos cambios que supongan más esfuerzo y más tarde aquellos con un esfuerzo mínimo.
PC | PRIORIDAD
|-----------|--------------|
|PC1 | 1
|PC2 | 2

### Asignación de tareas
Las tareas a realizar para los cambios serían las siguientes:

* T1: Creación de una nueva variable de tipo String y sustitución de todos los return por una asignación de el valor deseado a esta variable. Añadir return al final del método.

* T2: Cambiar los nombres de la clase **calculoBisiesto**

La asignación de tareas, se acuerda en el equipo de la siguiente forma:

* T1 - Jorge López Villamayor
* T2 - Alonso Villamayor Moreno

### Plan de mantenimiento
El plan de mantenimiento se acuerda a día 21/12/2022, con fecha de inicio y final ese mismo día, por el esfuerzo estimado de realización, que se estima en 1,5h, pero puede ser menor. Así, el plan de mantenimiento comenzaría a las 17:30h de ese día y terminaría a las 19:30h. Las tareas, con sus duraciones, se expresan en la siguiente tabla:

TAREA | ENCARGADO | DURACIÓN | HORA LÍMITE
-- | -- | -- | --
T1 | JORGE | 30 MIN | 18:00h
T2 | ALONSO | 30 MIN | 18:30h
Informes | ALONSO Y JORGE | 1 HORA | 19:30h

### Registro de aprobación

El registro de aprobación es aprobado por los integrantes del equipo a día 21/12/2022. Se crean los issues y se realizan todas las tareas, cerrando los issues correspondientes a la milestone "Mantenimiento". A continuación podemos ver una captura que verifica que todos los issues están cerrados, así como los incrementos mediante commits: NOTA: Tras algunos problemas a la hora de subir los informes, hay 1 commit sobre la rama Mantenimiento que es el incremento real de esta.

![image](https://user-images.githubusercontent.com/72616700/208978441-ae1513e4-3647-4530-bc13-2fc7d572c699.png)


![image](https://user-images.githubusercontent.com/72616700/208978731-20f5722c-e83c-4835-8885-562eb52dd861.png)


## Informe de ejecución

### Uso de ramas para cambios en mantenimiento

Para tratar con el mantenimiento, se crea la rama Mantenimiento, que contendrá los informes y cambios correspondientes a los incrementos de estos. A su vez, en caso de que los cambios sean fructíferos, se planteará la opción de realizar un pull&request hacia la rama main, con el objetivo de incrementar esta hasta su versión 1.0.0, ya con el mantenimiento comprobado.

Actualización: Se decide crear un nueva rama, Pruebas, que contendrá la copia del main antes del merge con Mantenimiento, para que quede constancia del estado inicial del sistema, tras la primera iteración relacionada con la creación y las pruebas iniciales.

### Estado del sistema tras los cambios

Tras realizar la ejecución de los plugins sobre el proyecto, obtenemos los informes generados por estos. Como era de esperar, los cambios realizados han solucionado los problemas relacionados de la T1, T2 y T3, aunque el problema relacionado con la T4 no ha sido solucionado. Tras un pequeño análisis, el equipo no ha sido capaz de encontrar solución a este, por lo que se planteará para futuros mantenimientos, en los que un equipo con mayor experiencia pueda llegar a una solución.

En cuanto a los nuevos errores encontrados, son errores de formato que de ser solucionados, generarían errores de funcionamiento del sistema, por lo que se decide ignorarlos, ya que no son críticos para el sistema. Esto sería un resumen de toda la información proporcionada por la herramienta PMD.

En la herramienta Findbugs, vemos un cambio muy importante, ya que pasamos de tener 3 bugs maliciosos con prioridad media, a haberlos solucionado, mediante la tarea T3.

Añadido a esto, tras los cambios, la cobertura de sentencias pasa de un 85% a un 86,6%, que no es un cambio significativo, pero es un dato a destacar.












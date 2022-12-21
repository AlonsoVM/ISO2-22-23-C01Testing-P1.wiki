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

* PC1: renombrar la clase fechaP por FechaP

* PC2: renombrar la clase calculoBisiesto por CalculoBisiesto

Con estos cambios se satisfarían todos los criterios propuestos por PMD/Findbugs para mejorar el código.

### Análisis de viabilidad
Para cada cambio, la viabilidad será diferente, por lo que analizaremos estos de forma individual:

* PC1: 

* PC2:

En resumen, los cuatro cambios propuestos son viables, por lo que se realizarán en su totalidad. El orden se define en las secciones siguientes.

### Criterio de prioridad
El criterio de prioridad se ha organizado de acuerdo al nivel de esfuerzo de solución del error. Por ello, se producirán primero aquellos cambios que supongan más esfuerzo y más tarde aquellos con un esfuerzo mínimo.
PC | PRIORIDAD
|-----------|--------------|
|PC1 | 1
|PC2 | 1

###Asignación de tareas
Las tareas a realizar para los cambios serían las siguientes:

* T1:
* T2:

La asignación de tareas, se acuerda en el equipo de la siguiente forma:

* T1 - JORGE
* T2 - ALONSO

### Plan de mantenimiento
El plan de mantenimiento se acuerda a día 21/12/2022, con fecha de inicio y final ese mismo día, por el esfuerzo estimado de realización, que se estima en 1,5h, pero puede ser menor. Así, el plan de mantenimiento comenzaría a las 17:30h de ese día y terminaría a las 20:30h. Las tareas, con sus duraciones, se expresan en la siguiente tabla:

TAREA | ENCARGADO | DURACIÓN | HORA LÍMITE
-- | -- | -- | --
T1 | JORGE | 1 HORA | 18:30h
T2 | ALONSO | 1 HORA | 19:30h
Informes | ALONSO Y JORGE | 1 HORA | 20:30h

### Registro de aprobación

## Informe de ejecución

### Uso de ramas para cambios en mantenimiento








# Informe general
En esta sección se explicara las pruebas llevadas acabo en el software.
# Estrategia
La estrategia que hemos seguido, ha sido obtener un nivel de cobertura del 75%, para ello y viendo el código sobre el que había que ejecutar las pruebas, hemos seleccionado la cobertura de decisiones debido a la simplicidad del código. Esto es debido a que la mayoría de las decisiones vienen condicionadas por un if. De tal modo que al evaluar todas la decisiones del programa a verdadero y falso, se alcanzará una cobertura del 75%.
# Casos de prueba
Para definir los casos de prueba, nos apoyaremos en la documentación generado durante el ejercicio teórico de esta misma asignatura. Para ello se ha construido una con lo parámetros, clases de equivalencia y valores de prueba.
 
![Captura de pantalla 2022-12-21 150536](https://user-images.githubusercontent.com/114908143/208924026-dd205e49-27de-442c-973d-cd62ba9acb68.png)

Tablas de verdad del método principal:
![Captura de pantalla 2022-12-21 152220](https://user-images.githubusercontent.com/114908143/208927401-680d7d00-43a6-406e-aeb8-a5f773a90807.png)




A partir de esto, el conjunto de casos de prueba generado es el siguiente:
![Captura de pantalla 2022-12-21 151120](https://user-images.githubusercontent.com/114908143/208925258-a8c24db9-a70f-40a5-8677-f529e9fefafc.png)

# Soluciones para los test
Una vez generado los test, se ha tenido que rectificar el conjunto de casos de prueba, ya que para nuestra clase "fechaP", no se alcanzaba el nivel de cobertura deseado. Inspeccionado los informes de Jacoco, hemos observado que el problema que nos hacía bajar esa cobertura, eran los getters y setters de dicha clase. Para solucionarlo, se han añadido dos test más:
![Captura de pantalla 2022-12-21 151552](https://user-images.githubusercontent.com/114908143/208926104-1f00ea23-c7ed-4436-8384-110e2bee4641.png)

# Informe Surefire
![Captura de pantalla 2022-12-21 151853](https://user-images.githubusercontent.com/114908143/208926644-f164d613-42ca-4027-acf4-a035f9dd4eaa.png)

![Captura de pantalla 2022-12-21 151941](https://user-images.githubusercontent.com/114908143/208926817-43ec5077-1dce-4f0e-ae8e-2684f60f024a.png)

![Captura de pantalla 2022-12-21 152034](https://user-images.githubusercontent.com/114908143/208926942-985fe53b-9cef-45d8-9fda-82c7c030b4e5.png)

# Informe Jacoco
Cobertura a nivel de paquete:
![Captura de pantalla 2022-12-21 152548](https://user-images.githubusercontent.com/114908143/208928089-8a043314-77da-42bb-a053-d2223dadd4af.png)

Cobertura a nivel de clase:
![Captura de pantalla 2022-12-21 152819](https://user-images.githubusercontent.com/114908143/208928640-c1ba8533-ab10-4663-ae93-d9c3462d25a6.png)

Análisis del método principal:

![image](https://user-images.githubusercontent.com/114908143/208928865-28d2e4fc-ebf0-46a8-a7aa-608837c54a0c.png)

Análisis de la clase:

![image](https://user-images.githubusercontent.com/114908143/208929106-9c9d43ee-9b63-408c-882d-572f906a96c2.png)

Una vez analizado estos resultados se ha eliminado la clase Excepción ya que finalmente no fue necesaria.












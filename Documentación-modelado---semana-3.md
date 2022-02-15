## Dashboard 2: 

### 1. Variables en base de datos original
Para la elaboración del segundo dashboard, se utilizó la base de encuestas a gerentes de [AskAManager](https://docs.google.com/spreadsheets/d/1IPS5dBSGtwYVbjsfbaMCYIWnOuRmJcbequohNxCyGVw/edit?resourcekey#gid=1625408792), la cual tiene respuestas sobre las siguientes variables:

|  Variable | Tipo  | Descripción  |   
|---|---|---|
|_Timestamp_ | Fecha | Registro de las respuestas de la encuesta en la base (desde 27 de abril de 2021). |
|_How old are you?_ | Texto | Rango de edad del encuestado. |
|_Industry_ | Texto | Industria en la que trabaja el encuestado. |
|_Job tittle_ | Texto | Cargo que desempeña el encuestado. |
|_Additional context on job title_ | Texto | Contexto adicional sobre el cargo. |
|_Annual salary_ | Número | Salario anual. |
|_Other monetary comp_ | Número | compensaciones monetarias adicionales.|
|_Currency_ | Texto | Moneda del salario y compensaciones. |
|_Currency - other_ | Texto | Otra moneda diferente a la antes especificada. |
|_Additional context on income_ | Texto | Contexto adicional sobre los ingresos. |
|_Country_ | Texto | País en el que trabaja. |
|_State_ | Texto | Estado de Estados Unidos en el que trabaja. |
|_City_ | Texto | Ciudad en la que trabaja. |
|_Overall years_ | Texto | Años de experiencia profesional total. |
|_Years of experience_ | Texto | Años de experiencia profesional específica en el campo en el que trabaja. |
|_Highest level of education completed_ | Texto | Nivel de escolaridad más alto alcanzado. |
|_Gender_ | Texto | Género del encuestado. |
|_Race_ | Texto | Raza del encuestado. |


### 2. Variables luego de modeladas
Se encontró además que campos de escritura libre no eran unifores e incluso algunos no podrían aportar mucha información en su conjunto. Adicionalmente, las varibles relacionadas al salario y a las compensaciones se conviritieron a peso COP para facilitar su análisis y comparación. De esta manera, se seleccionaron las siguientes variables para el análisis:
 
|  Variable | Tipo  | Descripción  |   
|---|---|---|
|_How old are you?_ | Texto | Rango de edad del encuestado. Se registraron siete diferentes respuestas para este campo: under 18 (menores a 18 años), 18-24, 25-34, 35-44, 45-54, 55-64, 65 or over (65 o mayores). |
|_Industry_ | Texto | Industria en la que trabaja el encuestado. Se registraron 52 diferentes respuestas entre las que se encuentran Law (derecho), Education (educación), Acounting, Bankig & Finance (Contabilidad, banca y finanzas), entre otras. |
|_Annual salary_ | Número | Salario anual en moneda original eliminando comas (,) como separador de miles. |
|_Other monetary comp_ | Número | Compensaciones monetarias adicionales eliminando comas (,) como separador de miles. |
|_Currency_ | Texto | Moneda del salario y compensaciones. |
|_Currency - other_ | Texto | Otra moneda diferente a la antes especificada. |
|_Country_ | Texto | País en el que trabaja.|
|_State_ | Texto | Estado de Estados Unidos en el que trabaja. |
|_City_ | Texto | Ciudad en la que trabaja.|
|_Overall years_ | Texto | Años de experiencia profesional total.|
|_Years of experience_ | Texto | Años de experiencia profesional específica en el campo en el que trabaja.|
|_Highest level of education completed_ | Texto | Nivel de escolaridad más alto alcanzado.|
|_Gender_ | Texto | Género del encuestado.|
|_Race_ | Texto | Raza del encuestado.|
|_Country clean_ | Geográfica | País en el que trabaja uniforme sin errores de ortografía.|
|_City clean_ | Geográfica | Ciudad en la que trabaja uniforme sin errores de ortografía.|
|_Exchange rate COP_ | Número | Tasa de cambio a pesos colombianos.|
|_Annual salary COP_ | Número | Salario anual en pesos colombiano.|
|_Other monetary comp COP_ | Número | Compensaciones monetarias adicionales en pesos colombianos.|

Y se eliminaron las siguientes:

|  Variable | Tipo  | Descripción  |   
|---|---|---|
|_Job tittle_ | Texto | Cargo que desempeña el encuestado.|
|_Additional context on job title_ | Texto | Contexto adicional sobre el cargo.|
|_Additional context on income_ | Texto | Contexto adicional sobre los ingresos.|


### 3. Paso a paso
En caso de necesitar actualizar o reproducir el [Dashboard](https://datastudio.google.com/reporting/69da787c-c2e0-41fc-a64b-80f5d7d93d2f) generado se deben seguir los siguentes pasos: (es importante tener en cuenta que se debe tener acceso a un IDE de Python.)

1. Descargar la base _Ask A Manager Salary Survey 2021 (Responses)_ en el siguiente [link](https://docs.google.com/spreadsheets/d/1IPS5dBSGtwYVbjsfbaMCYIWnOuRmJcbequohNxCyGVw/edit?resourcekey#gid=1625408792) y guardarla en una carpeta de fácil acceso (por ejemplo, Drive).
2. Abrir IDE de python (por ejemplo, Colab de Google) y cargar la base descargada con el siguiente código:

 ```py
 #Se importan las librerías: 
 import pandas as pd
 
 #Se cargan las bases de datos: 
 base = pd.read_csv('/content/drive/MyDrive/MIAD/Storytelling/Copia de Ask A Manager Salary Survey 2021 (Responses) - Form Responses 1.csv')
 base_ciudad_pais = pd.read_csv('/content/drive/MyDrive/MIAD/Storytelling/worldcities.csv', sep=";")
 ```

3. Con el objetivo de limpiar los registros sobre ciudad y país, se hace uso de la librería _difflib_ dentro de la cula se encuentra el método _.get_close_matches()_ que encuentra aquella palabra que más se acerque (parezca) a la del registro. Para ello se debe ejecutar el siguiente código:

 ```py
 #Se importan las librerías: 
 import difflib

 #Para las ciudades se comparan los valores únicos de la columna City de la base de respuestas con la columna city de la base de ciudades y países del mundo, cada vez que se encuentre una ciudad que se aproxime a la registrada se guarda en la lista closest. 
 unicos = pd.DataFrame(base['City'].unique())
 lista = base_ciudad_pais['city']

 closest = []

 for i in unicos[0]:
   try:
     ciudad = difflib.get_close_matches(i, lista, 1)
   except:
     ciudad = ""
   #print(ciudad)
   closest.append(ciudad)

 #Para los países comparan los valores únicos de la columna Country de la base de respuestas con la columna country de la base de ciudades y países del mundo, cada vez que se encuentre un país que se aproxime al registrada se guarda en la lista closest_pais. 
 unicos_pais = pd.DataFrame(base['Country'].unique())
 lista_pais = base_ciudad['country']

 closest_pais = []

 for i in unicos_pais[0]:
   try:
     pais = difflib.get_close_matches(i, lista_pais, 1)
   except:
     pais = ""
   #print(ciudad)
   closest_pais.append(pais)

 #Las anteriores listas se guardan como "City clean y "Country_clean" para ciudad y país, respectivamente:
 unicos = pd.DataFrame(base['City'].unique())
 unicos['City_clean'] = closest
 unicos = unicos.rename(columns={0: 'City'})
 base_fin = base.merge(unicos, on='City', how='left')
 base_fin.drop('City', axis = 1)

 unicos_pais['Country_clean'] = closest_pais
 unicos_pais = unicos_pais.rename(columns={0: 'Country'})
 base_fin = base_fin.merge(unicos_pais, on='Country', how='left')
 base_fin.drop('Country', axis = 1)

 #Además, se corrigen campos con comas para evitar problemas en la importación al Dashboard:
 base_fin = base_fin.replace(',','', regex = True)
 ```

4. Guardar la base limpia en la ruta deseada reemplazando el valor que está entre comillas con el siguiente código:
 ```py
 base_fin.to_csv('/content/drive/MyDrive/MIAD/Storytelling/base_limpia.csv', index=False, sep=",")
 ```
5. Cargar la base en la herramienta de visualización elegida (por ejemplo, Data Studio de Google).
6. Verificar que las variables tengan asociado correctamente el tipo de dato (_annual salary_ y _other monetary comp_ como número). En Data Studio se realiza modificando el campo de la mitad:
![](https://github.com/MariaPaulaSD/Visualizacion/blob/main/Tipo%20de%20par%C3%A1metro.png)
7. Para convertir el salario y las compensaciones a pesos colombianos, se crea un campo calculado con la tasa de cambio de cada moneda a pesos colombianos (ver [tasas cambio](https://www.xe.com/currencytables/?from=COP) a la fecha de corte elegida). En Data Studio se puede crear el campo con el siguiente código:

```sql
CASE
  WHEN TRIM(Currency) = "USD" THEN 3922.45
  WHEN TRIM(Currency) = "GBP" THEN 5300.6
  WHEN TRIM(Currency) = "CAD" THEN  3088.54
  WHEN TRIM(Currency) = "EUR" THEN  4457.32
  WHEN TRIM(Currency) = "AUD/NZD" THEN 2617.97
  WHEN TRIM(Currency) = "CHF" THEN 4217.68
  WHEN TRIM(Currency) = "ZAR" THEN 258.05
  WHEN TRIM(Currency) = "SEK" THEN 419.96
  WHEN TRIM(Currency) = "HKD" THEN  502.87
  WHEN TRIM(Currency) = "JPY" THEN  33.96
  WHEN TRIM(Currency) = "Other" AND TRIM(Currency - other) = "USD" THEN  3922.45
  WHEN TRIM(Currency) = "Other" AND TRIM(Currency - other) = "ARS" THEN  36.95
  WHEN TRIM(Currency) = "Other" AND TRIM(Currency - other) = "AUD" THEN  2801.75
  WHEN TRIM(Currency) = "Other" AND TRIM(Currency - other) = "BDT" THEN  46.21
  WHEN TRIM(Currency) = "Other" AND TRIM(Currency - other) = "BRL" THEN  748.55
  WHEN TRIM(Currency) = "Other" AND TRIM(Currency - other) = "CAD" THEN  3088.54
  WHEN TRIM(Currency) = "Other" AND TRIM(Currency - other) = "CHF" THEN  4217.68
  WHEN TRIM(Currency) = "Other" AND TRIM(Currency - other) = "CNY" THEN  617.7
  WHEN TRIM(Currency) = "Other" AND TRIM(Currency - other) = "CZK" THEN  181.09
  WHEN TRIM(Currency) = "Other" AND TRIM(Currency - other) = "DKK" THEN  598.84
  WHEN TRIM(Currency) = "Other" AND TRIM(Currency - other) = "EUR" THEN  4457.32
  WHEN TRIM(Currency) = "Other" AND TRIM(Currency - other) = "GBP" THEN  5300.61
  WHEN TRIM(Currency) = "Other" AND TRIM(Currency - other) = "HRK" THEN  590.73
  WHEN TRIM(Currency) = "Other" AND TRIM(Currency - other) = "IDR" THEN  0.27
  WHEN TRIM(Currency) = "Other" AND TRIM(Currency - other) = "ILS" THEN  1206.9
  WHEN TRIM(Currency) = "Other" AND TRIM(Currency - other) = "INR" THEN  52.05
  WHEN TRIM(Currency) = "Other" AND TRIM(Currency - other) = "KRW" THEN  3.26
  WHEN TRIM(Currency) = "Other" AND TRIM(Currency - other) = "LKR" THEN  19.32
  WHEN TRIM(Currency) = "Other" AND TRIM(Currency - other) = "MXN" THEN  190.96
  WHEN TRIM(Currency) = "Other" AND TRIM(Currency - other) = "MYR" THEN  936.14
  WHEN TRIM(Currency) = "Other" AND TRIM(Currency - other) = "NIS" THEN  1212.5
  WHEN TRIM(Currency) = "Other" AND TRIM(Currency - other) = "NOK" THEN  441.22
  WHEN TRIM(Currency) = "Other" AND TRIM(Currency - other) = "NTD" THEN  141.47
  WHEN TRIM(Currency) = "Other" AND TRIM(Currency - other) = "NZD" THEN  2614.96
  WHEN TRIM(Currency) = "Other" AND TRIM(Currency - other) = "PHP" THEN  76.49
  WHEN TRIM(Currency) = "Other" AND TRIM(Currency - other) = "PNL" THEN  975.73
  WHEN TRIM(Currency) = "Other" AND TRIM(Currency - other) = "RMB" THEN  617.51
  WHEN TRIM(Currency) = "Other" AND TRIM(Currency - other) = "SAR" THEN  1045.98
  WHEN TRIM(Currency) = "Other" AND TRIM(Currency - other) = "SEK" THEN  419.96
  WHEN TRIM(Currency) = "Other" AND TRIM(Currency - other) = "SGD" THEN  2905.51
  WHEN TRIM(Currency) = "Other" AND TRIM(Currency - other) = "THB" THEN  119.91
  WHEN TRIM(Currency) = "Other" AND TRIM(Currency - other) = "TRY" THEN  290.12
  WHEN TRIM(Currency) = "Other" AND TRIM(Currency - other) = "TTD" THEN  577.78
  WHEN TRIM(Currency) = "Other" AND TRIM(Currency - other) = "ZAR" THEN  258.05
  ELSE 1
END
```
8. Esta tasa de cambio se multiplica por las varialbes annual salary y other monetary comp, respectivamente. Para hacerlo se pueden crear dos cambos calculados para cada variable como en el paso anterior.
9. Crear las visualizaciones deseadas. 
  * Si se desea incluir un mapa, hacer uso de los campos _city clean_ y _country clean_. 
  * Si se desea usar el máximo o el promedio del campo _annual salary COP_ solo se debe elegir como métrica y seleccionar el tipo de agregación que se desea:
![](https://github.com/MariaPaulaSD/Visualizacion/blob/main/Promedio.png)

10. Finalmente, concluir sobre lo observado.

Ver resultado del paso a paso en el link al [Dashboard](https://datastudio.google.com/reporting/69da787c-c2e0-41fc-a64b-80f5d7d93d2f).
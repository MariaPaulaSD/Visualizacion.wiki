## Dashboard 2: 

Para la elaboración del segundo dashboard, se utilizó la base de encuestas a gerentes de [AskAManager](https://docs.google.com/spreadsheets/d/1IPS5dBSGtwYVbjsfbaMCYIWnOuRmJcbequohNxCyGVw/edit?resourcekey#gid=1625408792), la cual tiene respuestas sobre las siguientes variables:

  * _Timestamp_ (tipo fecha): registro de las respuestas de la encuesta en la base (27 y 28 de abril de 2021). 
  * _How old are you?_ (tipo texto): rango de edad del encuestado.
  * _Industry_ (tipo texto)_: industria en la que trabaja el encuestado.  
  * _Job tittle_ (tipo texto)_: cargo que desempeña el encuestado.
  * _Additional context on job title_ (tipo texto): contexto adicional sobre el cargo.
  * _Annual salary_ (tipo número)_: salario anual.
  * _Other monetary comp_ (tipo número)_: compensaciones monetarias adicionales.
  * _Currency_ (tipo texto)_: moneda del salario y compensaciones.
  * _Currency - other_ (tipo texto)_: otra moneda diferente a la antes especificada.
  * _Additional context on income_ (tipo texto)_: contexto adicional sobre los ingresos.
  * _Country_ (tipo texto)_: país en el que trabaja.
  * _State_ (tipo texto)_: estado de Estados Unidos en el que trabaja.
  * _City_ (tipo texto)_: ciudad en la que trabaja.
  * _Overall years_ (tipo texto)_: años de experiencia profesional total.
  * _Years of experience_ (tipo texto)_: años de experiencia profesional específica en el campo en el que trabaja.
  * _Highest level of education completed_ (tipo texto)_: nivel de escolaridad más alto alcanzado.
  * _Gender_ (tipo texto)_: género del encuestado.
  * _Race_ (tipo texto)_: raza del encuestado.

Se encontró además que campos de escritura libre no eran unifores e incluso algunos no podrían aportar mucha información en su conjunto. Adicionalmente, las varibles relacionadas al salario y a las compensaciones se conviritieron peso COP para facilitar su análisis. De esta manera se seleccionaron las siguientes variables para el análisis:
 
  * _How old are you?_ (tipo texto): rango de edad del encuestado. Se registraron siete diferentes respuestas para este campo: under 18 (menores a 18 años), 18-24, 25-34, 35-44, 45-54, 55-64, 65 or over (65 o mayores).
  * _Industry_ (tipo texto)_: industria en la que trabaja el encuestado. Se registraron 52 diferentes respuestas entre las que se encuentran Law (derecho), Education (educación), Acounting, Bankig & Finance (Contabilidad, banca y finanzas), entre otras.
  * _Annual salary_ (tipo número)_: salario anual en moneda original eliminando comas (,) como separador de miles.
  * _Other monetary comp_ (tipo número)_: compensaciones monetarias adicionales eliminando comas (,) como separador de miles.
  * _Currency_ (tipo texto)_: moneda del salario y compensaciones.
  * _Currency - other_ (tipo texto)_: otra moneda diferente a la antes especificada.
  * _Country_ (tipo texto)_: país en el que trabaja.
  * _State_ (tipo texto)_: estado de Estados Unidos en el que trabaja.
  * _City_ (tipo texto)_: ciudad en la que trabaja.
  * _Overall years_ (tipo texto)_: años de experiencia profesional total.
  * _Years of experience_ (tipo texto)_: años de experiencia profesional específica en el campo en el que trabaja.
  * _Highest level of education completed_ (tipo texto)_: nivel de escolaridad más alto alcanzado.
  * _Gender_ (tipo texto)_: género del encuestado.
  * _Race_ (tipo texto)_: raza del encuestado.
  * _Country clean_ (tipo geográfica)_: país en el que trabaja uniforme sin errores de ortografía.
  * _City clean_ (tipo geográfica)_: ciudad en la que trabaja uniforme sin errores de ortografía.
  * _Annual salary COP_ (tipo número)_: salario anual en pesos colombiano. Valor mayor y menor.
  * _Other monetary comp COP_ (tipo número)_: compensaciones monetarias adicionales en pesos colombianos. Valor mayor y menor.

Y se eliminaron las siguientes:
  * _Job tittle_ (tipo texto)_: cargo que desempeña el encuestado.
  * _Additional context on job title_ (tipo texto): contexto adicional sobre el cargo.
  * _Additional context on income_ (tipo texto)_: contexto adicional sobre los ingresos.

En caso de necesitar actualizar el reporte generado se debe hacer lo siguiente:
Nota: se requiere acceso a algún IDE de ptyhon.

1. Descargar la base dXXX url. Guardarla en una carpeta de fácil acceso (por ejemplo; Drive).
2. Abrir IDE de python (como Colab) y cargar la base descargada.
3. Ejecutar el código. Este tiene como objetivo encontrar de una lista de países y ciudades del mundo aquella palabra que más se parezca a la registrada en la base, lo cual se logra a través de la librería _difflib_.

 ```py
 #Se importan las librerías: 
 import difflib
 import pandas as pd

 #Se cargan las bases de datos: 
 base = pd.read_csv('/content/drive/MyDrive/MIAD/Storytelling/Copia de Ask A Manager Salary Survey 2021 (Responses) - Form Responses 1.csv')
 base_ciudad_pais = pd.read_csv('/content/drive/MyDrive/MIAD/Storytelling/worldcities.csv', sep=";")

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

 #Finalmente se guarda la base limpia:
 base_fin.to_csv('/content/drive/MyDrive/MIAD/Storytelling/base_limpia.csv', index=False, sep=",")
 ```
4. Cargar la base en el reporte de este [link](https://datastudio.google.com/reporting/69da787c-c2e0-41fc-a64b-80f5d7d93d2f).
5. Modificar tipos de variables XX a CC.
6. Crear campo calculado o modificar el existente para multiplicar por tasa de cambio vigente.
7. Verificar que el mapa tenga los XX campos. Campos de gráficas.
8. Actualizar las conclusiones del reporte de acuerdo a los nuevos datos.


Variables en base de datos original. Tengan en cuenta que, al describir esta base de datos, los nombres de las variables deben estar escritas en inglés, tal cual las encuentran en la base de datos original, mientras que las descripciones sí deben estar escritas en español. Esto permite a los otros miembros del grupo volver a la base original y reconocer las variables que están describiendo: 
        Tipo de variable (número, texto, etc.). 

        Descripción de variable.  

    Variables luego de modeladas. Durante el modelado, ustedes pueden cambiar el nombre de las variables, las pueden dejar en inglés o traducirlas al español. En cualquier caso, por buena práctica, decidan qué idioma van a usar y sean consistentes con esa decisión en todas las variables: 

        Tipo de variable. 

        Descripción corta, máximo 1 párrafo. 

    Describir paso a paso lo que una persona debería hacer para actualizar los datos y aplicar el modelado que han diseñado. Piensen esta sección como una ayuda a alguien que los va a reemplazar en el trabajo. Esta persona debe entender con precisión cómo replicar lo que diseñaron. Este paso a paso asume que la estructura de la base de datos original no cambia en nuevas versiones. Puede ser tan detallada como ustedes quieran, pero debe ser muy claro cómo crear los nuevos campos y procedimientos para limpiar.  

[Dashboard](https://datastudio.google.com/reporting/69da787c-c2e0-41fc-a64b-80f5d7d93d2f)
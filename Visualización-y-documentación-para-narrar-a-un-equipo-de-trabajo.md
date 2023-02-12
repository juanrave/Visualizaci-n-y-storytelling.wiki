[![Visualización](https://user-images.githubusercontent.com/25982966/218342742-5fa992de-cdd4-4c43-b5c7-eef735e5e217.png)](https://lookerstudio.google.com/reporting/dbc36c4a-f646-482c-8986-96889f4bbf65)   

[![Visualización](https://user-images.githubusercontent.com/25982966/218342917-e3c2b099-8799-48c0-8062-5f1ce96f24ce.png)](https://lookerstudio.google.com/reporting/dbc36c4a-f646-482c-8986-96889f4bbf65)   
[Ver tablero de control](https://lookerstudio.google.com/reporting/dbc36c4a-f646-482c-8986-96889f4bbf65)

## Documentación del modelo de datos
## 1. Variables en base de datos original
#### Timestamp
<details>
 <summary>Fecha y hora en el cual fue registrada la encuesta.</summary>

##### Naturaleza
> Fecha

##### Estadísticas

> | Cantidad  |  Valores únicos | Primera encuesta registrada | Ultima encuesta registrada |
> |-----------|-----------------|-----------------|--------------------------------|
> | 27935     |  27930| 2021-04-27 11:02:09           | 2023-02-05 23:44:56|

</details>

#### How old are you?

<details>
 <summary>Indica el rango de edades en el cual se encuentra el encuestado.</summary>

##### Naturaleza
> Texto

##### Estadísticas

> | Cantidad  |  Valores únicos | Valor mas común | Frecuencia del valor mas común |
> |-----------|-----------------|-----------------|--------------------------------|
> | 27935     |  7              | 25-34           | 12603  |

#### Valores únicos
* 25-34
* 45-54
* 35-44
* 18-24
* 65 or over
* 55-64
* under 18

</details>

#### What industry do you work in?
<details>
 <summary>Corresponde al tipo de industria en la cual labora el encuestado.</summary>

##### Naturaleza
> Texto

##### Estadísticas

> | Cantidad  |  Valores únicos | Valor mas común | Frecuencia del valor mas común |
> |-----------|-----------------|-----------------|--------------------------------|
> | 27863     |  1209           | Computing or Tech | 4670|

#### Valores únicos (solo se presentan algunos)
Education (Higher Education)
Computing or Tech
Accounting, Banking & Finance
Environmental science
User Experience Design
Fast food

</details>

#### Job title
<details>
 <summary>Corresponde al cargo desempeñado.</summary>

##### Naturaleza
> Texto

##### Estadísticas

> | Cantidad  |  Valores únicos | Valor mas común | Frecuencia del valor mas común |
> |-----------|-----------------|-----------------|--------------------------------|
> | 27935|  14285| Software Engineer | 286|

#### Valores únicos
NA

</details>

#### If your job title needs additional context?
<details>
 <summary>Indica si el cargo desempeñado requiere un contexto adicional.</summary>

##### Naturaleza
> Texto

##### Estadísticas

> | Cantidad  |  Valores únicos | Valor mas común | Frecuencia del valor mas común |
> |-----------|-----------------|-----------------|--------------------------------|
> | 7231|  6970| Fundraising | 20|

#### Valores únicos
* High school
* FT
* Data developer/ETL Developer
* I work for a museum and edit the labels that go up on the wall
* In-house counsel and other duties at a corporation
* I hold several different jobs throughout the year
* working at summer camps, as a tutor, and in university orientation

</details>

#### What is your annual salary?
<details>
 <summary>Salario anual.</summary>

##### Naturaleza
> Numérico

##### Estadísticas

> | Cantidad  | Media           | Desviación estándar | Mínimo | Máximo                 |
> |-----------|-----------------|---------------------|--------|------------------------|
> | 27935     |  147316.8       | 5419928             | 0      | 870000000              |

#### Valores únicos
NA

</details>

#### How much additional monetary compensation do you get
<details>
 <summary>Compensaciones adicionales al cargo que desempeña, como bonos, primas, etc.</summary>

##### Naturaleza
> Numérico

##### Estadísticas

> | Cantidad  | Media           | Desviación estándar | Mínimo | Máximo                 |
> |-----------|-----------------|---------------------|--------|------------------------|
> | 20684     |  18213.88       | 835704.2            | 0      | 120000000              |

#### Valores únicos
NA

</details>

#### Please indicate the currency
<details>
 <summary>Corresponde al tipo de moneda en el cual es pagado el salario.</summary>

##### Naturaleza
> Texto

##### Estadísticas

> | Cantidad  |  Valores únicos | Valor mas común | Frecuencia del valor mas común |
> |-----------|-----------------|-----------------|--------------------------------|
> | 27935|  11| USD| 23278 |

#### Valores únicos
* USD
* GBP
* CAD
* EUR
* AUD/NZD
* Other
* CHF
* ZAR
* SEK
* HKD
* JPY

</details>

#### If "Other," please indicate the currency here: 
<details>
 <summary>Si el tipo de pago no esta presente en los tipos de moneda anterior, se debe especificar la moneda.</summary>

##### Naturaleza
> Texto

##### Estadísticas

> | Cantidad  |  Valores únicos | Valor mas común | Frecuencia del valor mas común |
> |-----------|-----------------|-----------------|--------------------------------|
> | 197|  114 | USD| 11|

#### Valores únicos
* INR
* Peso Argentino
* 76302.34
* My bonus is based on performance up to 10% of salary
* I work for an online state university, managing admissions data. Not direct tech support. 
* 0.0
* MYR
* CHF
* KWD

</details>

#### If your income needs additional context
<details>
 <summary>Si la información de los ingresos que percibe, requieren un contexto adicional.</summary>

##### Naturaleza
> Texto

##### Estadísticas

> | Cantidad  |  Valores únicos | Valor mas común | Frecuencia del valor mas común |
> |-----------|-----------------|-----------------|--------------------------------|
> | 3034|  2971| Hourly| 4|

#### Valores únicos
* I work for a Charter School
* Commission based 
* ...
* Includes London weighting
* Very generous vacation policy
* housing allowance

</details>

#### What country do you work in?
<details>
 <summary>Pais en el que trabaja.</summary>

##### Naturaleza
> Texto

##### Estadísticas

> | Cantidad  |  Valores únicos | Valor mas común | Frecuencia del valor mas común |
> |-----------|-----------------|-----------------|--------------------------------|
> | 27935|  268| United States| 8958|

#### Valores únicos
* Japan
* US Gov position
* Csnada
* United StaresNew zealand
* Mainland China
* I.S.
* UK (Northern Ireland)
* NZ
* Hong Kong
* Taiwan
* Australia
* The Netherlands
* Cambodia

</details>

#### If you're in the U.S., what state do you work in?
<details>
 <summary>Si se encuentra ubicado en Estados Unidos, en que estado trabaja el encuestado.</summary>

##### Naturaleza
> Texto

##### Estadísticas

> | Cantidad  |  Valores únicos | Valor mas común | Frecuencia del valor mas común |
> |-----------|-----------------|-----------------|--------------------------------|
> | 22956|  131| California| 2601|

#### Valores únicos
* Massachusetts
* Tennessee
* Wisconsin
* South Carolina
* New Hampshire
* Arizona
* Missouri
* Florida
* Pennsylvania
* Michigan
* Minnesota
* Illinois
* California
* Georgia

</details>

#### What city do you work in?
<details>
 <summary>Ciudad donde labora.</summary>

##### Naturaleza
> Texto

##### Estadísticas

> | Cantidad  |  Valores únicos | Valor mas común | Frecuencia del valor mas común |
> |-----------|-----------------|-----------------|--------------------------------|
> | 27860|  4797| Boston | 771 |

#### Valores únicos
* Boston
* Cambridge
* Chattanooga
* Danvers
* MA (North of Boston) 
* Jersey CIty, bristol

</details>

#### How many years of professional work experience do you have overall?
<details>
 <summary>Indica cuántos años de experiencia laboral profesional tiene en general el encuestado.</summary>

##### Naturaleza
> Texto

##### Estadísticas

> | Cantidad  |  Valores únicos | Valor mas común | Frecuencia del valor mas común |
> |-----------|-----------------|-----------------|--------------------------------|
> | 27935|  8| 11 - 20 years| 9597|

#### Valores únicos
* 5-7 years
* 8 - 10 years
* 2 - 4 years
* 21 - 30 years
* 11 - 20 years
* 1 year or less
* 41 years or more
* 31 - 40 years

</details>

#### How many years of professional work experience do you have in your field?
<details>
 <summary>Cuantos anos de experiencia profesional se tienen en su campo.</summary>

##### Naturaleza
> Texto

##### Estadísticas

> | Cantidad  |  Valores únicos | Valor mas común | Frecuencia del valor mas común |
> |-----------|-----------------|-----------------|--------------------------------|
> | 27935|  8| 11 - 20 years| 6524|

#### Valores únicos
* 5-7 years
* 8 - 10 years
* 2 - 4 years
* 21 - 30 years
* 11 - 20 years
* 1 year or less
* 41 years or more
* 31 - 40 years

</details>

#### What is your highest level of education completed?
<details>
 <summary>Ultimo nivel de educación completado.</summary>

##### Naturaleza
> Texto

##### Estadísticas

> | Cantidad  |  Valores únicos | Valor mas común | Frecuencia del valor mas común |
> |-----------|-----------------|-----------------|--------------------------------|
> | 27722|  6| College degree| 13460|

#### Valores únicos
* Master's degree
* College degree
* PhD
* Some college
* High School
* Professional degree (MD, JD, etc.)

</details>

#### What is your gender?
<details>
 <summary>Genero del encuestado.</summary>

##### Naturaleza
> Texto

##### Estadísticas

> | Cantidad  |  Valores únicos | Valor mas común | Frecuencia del valor mas común |
> |-----------|-----------------|-----------------|--------------------------------|
> | 27769|  5| Woman| 21312|

#### Valores únicos
* Woman
* Non-binary 
* Man
* Other or prefer not to answer
* Prefer not to answer

</details>

#### What is your race? 
<details>
 <summary>Indica la raza del encuestado.</summary>

##### Naturaleza
> Texto

##### Estadísticas

> | Cantidad  |  Valores únicos | Valor mas común | Frecuencia del valor mas común |
> |-----------|-----------------|-----------------|--------------------------------|
> | 27767|  48| White| 23150|

#### Valores únicos
* Asian or Asian American
* Black or African American
* Another option not listed here or prefer not to answer
* Hispanic, Latino, or Spanish origin
* Hispanic, Latino, or Spanish origin, White
* Asian or Asian American, White
* Black or African American, White
* Middle Eastern or Northern African, White
* Middle Eastern or Northern African
* Native American or Alaska Native, White
* White, Another option not listed here or prefer not to answer
* Native American or Alaska Native

</details>

## 2. Variables luego de modeladas
> | Nombre de la variable |  Tipo de dato | Descripción | Nombre variable original |
> |-----------|-----------------|-----------------|--------------------------------|
> | fecha |  Fecha y hora| Fecha y hora registro encuesta           | Timestamp|
> | rango_edad | Texto | Rango de edad en el que se encuentra el encuestado           | How old are you?|
> | industria | Texto | Industria en la cual labora el encuestado| What industry do you work in?|
> | profesion |  Texto | Profesión del encuestado           | Job title|
> | contexto_profesion |  Texto | Contexto adicional de la profesión del encuestado | If your job title needs additional context|
> | salario_anual |  Numero | Salario anual del encuestado           | What is your annual salary?|
> | compensacion |  Numero | Compensación adicional que recibe el encuestado por su trabajo | How much additional monetary compensation do you get |
> | tipo_moneda |  Texto | Tipo de moneda en la cual el encuestado recibe su salario           | Please indicate the currency |
> | otro_tipo_moneda |  Texto | Si el salario se recibe en otro tipo de moneda a los presentes en la encuesta | If "Other," please indicate the currency here: |
> | contexto_ingresos |  Texto | Corresponde a una descripción adicional de los ingresos del encuestado  | If your income needs additional context |
> | pais |  Texto | Pais en el que labora el encuestado | What country do you work in?|
> | estado |  Texto | Estado en el que labora el encuestado si este labora en los Estados Unidos | If you're in the U.S., what state do you work in? |
> | ciudad |  Texto | Ciudad donde labora el encuestado           | What city do you work in? |
> | rango_experiencia |  Texto | Rango de anos de experiencia del encuestado           | How many years of professional work experience do you have overall?|
> | rango_experiencia_campo |  Texto | Corresponde a los anos de experiencia del encuestado en el campo en el que labora | How many years of professional work experience do you have in your field?|
> | nivel_educacion |  Texto | Ultimo grado de educación completado           | What is your highest level of education completed?|
> | genero|  Texto | Genero del encuestado | What is your gender?|
> | raza|  Texto | Raza del encuestado | What is your race?|
> | Pais_estandarizado |  Texto | Corresponde al nombre del país estandarizado | What country do you work in? |
> | Ciudad_estandarizada |  Texto | Corresponde al nombre de la ciudad estandarizado | What city do you work in? |
> | salario_anual_COP |  Numero | Salario anual del encuestado en pesos colombianos | What is your annual salary? |
> | compensacion_COP |  Numero | Compensaciones adicionales del encuestado en pesos colombianos | How much additional monetary compensation do you get |
> | salario_compensacion_COP |  Numero | Salario anual + Compensaciones adicionales del encuestado en pesos colombianos | |

## 3. Descripción paso a paso del proceso realizado para la limpieza de los datos
1. Se procede a estandarizar la columna **"What country do you work in?"** a través de la librería **dataprep** y la función **clean_country**. Esta librería tiene como objeto calcular la distancia entre los valores registrados en la columna y los nombres de los países, a través de la distancia de [Levenshtein Distance](https://en.wikipedia.org/wiki/Levenshtein_distance). 
La distancia de Levenshtein, corresponde al mínimo numero de ediciones de un solo carácter para cambiar una palabra en otra. 

```python
!pip install dataprep
from dataprep.clean import clean_country

clean_country(data, "What country do you work in?", fuzzy_dist=2)</code>
```

En donde:
* data : corresponde a nuestra fuente de datos originales
* "What country do you work in?" corresponde a la columna dentro del dataset a limpiar, en este caso País
* fuzzy_dist: distancia de edición máxima

2. La estandarizacion de la columna **"What city do you work in?"** se realiza a través del uso de la libreria FuzzyWuzzy y una lista con todos las ciudades del mundo la cual corresponde a [cities-list/list.txt](https://github.com/FinNLP/cities-list/blob/master/list.txt)  

```python
!pip install fuzzywuzzy[speedup]
from fuzzywuzzy import fuzz
from fuzzywuzzy import process

# cargamos la lista de todas las ciudades del mundo
cities = pd.read_table("/content/sample_data/list_cities.txt")

# convertimos la lista de ciudades en una cadena de caracteres, separando el nombre de cada ciudad por ','
x = cities.to_string(header=False, index=False, index_names=False).split('\n')
vals_citites = [','.join(ele.split()) for ele in x]

# recorremos la columna de las ciudades buscando a través de la libreria fuzzywuzzy el nombre de la ciudad a que mejor corresponda 
# y agregamos el valor resultando en una lista
values_clean = []
for w in data["What city do you work in?"].to_string(header=False):
    values_clean.append(process.extract(w, vals_citites, limit=1))
```

Al final del proceso agregaremos la lista resultante como una nueva columna de la fuente de datos.

3. Se procede con la carga del archivo con las 2 nuevas columnas sobre la herramienta Looker Studio a través de la opción +Add data > Google Sheets > seleccionamos el archivo resultado del paso anterior y lo adicionamos a nuestro tablero.
4. Procedemos a editar cada uno de los campos presentes en nuestra fuente de datos asignando de manera correcta el tipo de datos que contienen. 
5. Se crea un nuevo campo: salario_anual, el cual contiene en su interior una función para calcular el valor en pesos de los salarios de los encuestados que se encuentran en otras monedas. Se realiza la siguiente implementación:

```python
CASE WHEN Please indicate the currency = "USD" THEN What is your annual salary?* 4777
	WHEN Please indicate the currency = "GBP" THEN What is your annual salary?* 4777 * 1.2058
	WHEN Please indicate the currency = "CAD" THEN What is your annual salary?* 4777 * 0.74915
	WHEN Please indicate the currency = "EUR" THEN What is your annual salary?* 4777 * 1.0687
	WHEN Please indicate the currency = "AUD/NZD" THEN What is your annual salary?* 4777 * 0.69079
	WHEN Please indicate the currency = "CHF" THEN What is your annual salary?* 4777 * 1.0816
	WHEN Please indicate the currency = "ZAR" THEN What is your annual salary?* 4777 *  0.055867
	WHEN Please indicate the currency = "ZAR" THEN What is your annual salary?* 4777 *  0.055867
	WHEN Please indicate the currency = "SEK" THEN What is your annual salary?* 4777 * 0.095436
	WHEN Please indicate the currency = "HKD" THEN What is your annual salary?* 4777 * 0.12727
	WHEN Please indicate the currency = "JPY" THEN What is your annual salary?* 4777 * 0.0076082
	WHEN Please indicate the currency = "Other" AND If "Other," please indicate the currency here: = "USD" THEN What is your annual salary?* 4777
	ELSE What is your annual salary?
END
```

En esta implementacion, se tiene la TRM del día **10 de febrero de 2023** correspondiente a 4.777, la cual es multiplicada por el respectivo factor de conversión de acuerdo a los valores extraídos manualmente de (valores extraídos manualmente de [Xe Live Exchange Rates](https://www.xe.com/currencyconverter/)) 

6. Se implementa un nuevo campo para calcular las compensaciones anuales en pesos colombianos, la cual sigue la misma codificación del punto anterior:

```python
CASE WHEN Please indicate the currency = "USD" THEN How much additional monetary compensation do you get* 4777
	WHEN Please indicate the currency = "GBP" THEN How much additional monetary compensation do you get* 4777 * 1.2058
	WHEN Please indicate the currency = "CAD" THEN How much additional monetary compensation do you get* 4777 * 0.74915
	WHEN Please indicate the currency = "EUR" THEN How much additional monetary compensation do you get* 4777 * 1.0687
	WHEN Please indicate the currency = "AUD/NZD" THEN How much additional monetary compensation do you get* 4777 * 0.69079
	WHEN Please indicate the currency = "CHF" THEN How much additional monetary compensation do you get* 4777 * 1.0816
	WHEN Please indicate the currency = "ZAR" THEN How much additional monetary compensation do you get* 4777 *  0.055867
	WHEN Please indicate the currency = "ZAR" THEN How much additional monetary compensation do you get* 4777 *  0.055867
	WHEN Please indicate the currency = "SEK" THEN How much additional monetary compensation do you get* 4777 * 0.095436
	WHEN Please indicate the currency = "HKD" THEN How much additional monetary compensation do you get* 4777 * 0.12727
	WHEN Please indicate the currency = "JPY" THEN How much additional monetary compensation do you get* 4777 * 0.0076082
	WHEN Please indicate the currency = "Other" AND If "Other," please indicate the currency here: = "USD" THEN How much additional monetary compensation do you get* 4777
	ELSE What is your annual salary?
END
```
7. Se agrega el campo salario_anual_compensacion, el cual corresponde a la suma de los campos del punto 5 y 6 respectivamente.

## Fuentes importantes
[FuzzyWuzzy](https://pypi.org/project/fuzzywuzzy/)  
Fuzzy string matching like a boss. It uses [Levenshtein Distance](https://en.wikipedia.org/wiki/Levenshtein_distance) to calculate the differences between sequences in a simple-to-use package.

[![Visualizacion](https://user-images.githubusercontent.com/25982966/218177594-1741c71a-5a67-49de-9a7b-375f7ae34d9d.png)](https://lookerstudio.google.com/u/0/reporting/b73f0f98-4130-4e60-a1af-b3c3ae1fd532/page/0QZED)

## Create beautiful REST API docs authored in Markdown

- Adopted from: https://stubby4j.com/docs/admin_portal.html
- Inspired by Swagger API docs style & structure: https://petstore.swagger.io/#/pet

------------------------------------------------------------------------------------------
## Documentación del modelo de datos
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
#### How many years of professional work experience do you have in your field?
#### What is your highest level of education completed?
#### What is your gender?
#### What is your race? 

#### Documentación del modelo

<details>
 <summary><code>POST</code> <code><b>/</b></code> <code>(overwrites all in-memory stub and/or proxy-config)</code></summary>

##### Naturaleza

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | None      |  required | object (JSON or YAML)   | N/A  |


##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `201`         | `text/plain;charset=UTF-8`        | `Configuration created successfully`                                |
> | `400`         | `application/json`                | `{"code":"400","message":"Bad Request"}`                            |
> | `405`         | `text/html;charset=utf-8`         | None                                                                |

##### Example cURL

> ```javascript
>  curl -X POST -H "Content-Type: application/json" --data @post.json http://localhost:8889/
> ```

</details>

------------------------------------------------------------------------------------------

#### Listing existing stubs & proxy configs as YAML string

<details>
 <summary><code>GET</code> <code><b>/</b></code> <code>(gets all in-memory stub & proxy configs)</code></summary>

##### Parameters

> None

##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `text/plain;charset=UTF-8`        | YAML string                                                         |

##### Example cURL

> ```javascript
>  curl -X GET -H "Content-Type: application/json" http://localhost:8889/
> ```

</details>

<details>
 <summary><code>GET</code> <code><b>/{stub_numeric_id}</b></code> <code>(gets stub by its resource-id-{stub_numeric_id} in the YAML config)</code></summary>

##### Parameters

> | name              |  type     | data type      | description                         |
> |-------------------|-----------|----------------|-------------------------------------|
> | `stub_numeric_id` |  required | int ($int64)   | The specific stub numeric id        |

##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `text/plain;charset=UTF-8`        | YAML string                                                         |
> | `400`         | `application/json`                | `{"code":"400","message":"Bad Request"}`                            |

##### Example cURL

> ```javascript
>  curl -X GET -H "Content-Type: application/json" http://localhost:8889/0
> ```

</details>

<details>
  <summary><code>GET</code> <code><b>/{uuid}</b></code> <code>(gets stub by its defined uuid property)</code></summary>

##### Parameters

> | name   |  type      | data type      | description                                          |
> |--------|------------|----------------|------------------------------------------------------|
> | `uuid` |  required  | string         | The specific stub unique idendifier                  |

##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `text/plain;charset=UTF-8`        | YAML string                                                         |
> | `400`         | `application/json`                | `{"code":"400","message":"Bad Request"}`                            |

##### Example cURL

> ```javascript
>  curl -X GET -H "Content-Type: application/json" http://localhost:8889/some-unique-uuid-string
> ```

</details>


<details>
  <summary><code>GET</code> <code><b>/proxy-config/default</b></code> <code>(gets <b>default</b> proxy-config)</code></summary>

##### Parameters

> None

##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `text/plain;charset=UTF-8`        | YAML string                                                         |
> | `400`         | `application/json`                | `{"code":"400","message":"Bad Request"}`                            |

##### Example cURL

> ```javascript
>  curl -X GET -H "Content-Type: application/json" http://localhost:8889/proxy-config/default
> ```

</details>


<details>
  <summary><code>GET</code> <code><b>/proxy-config/{uuid}</b></code> <code>(gets proxy config by its uuid property)</code></summary>

##### Parameters

> | name   |  type      | data type      | description                                                  |
> |--------|------------|----------------|--------------------------------------------------------------|
> | `uuid` |  required  | string         | The specific proxy config unique idendifier                  |

##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `text/plain;charset=UTF-8`        | YAML string                                                         |
> | `400`         | `application/json`                | `{"code":"400","message":"Bad Request"}`                            |

##### Example cURL

> ```javascript
>  curl -X GET -H "Content-Type: application/json" http://localhost:8889/proxy-config/some-unique-uuid-string
> ```

</details>

------------------------------------------------------------------------------------------


#### Updating existing stubs & proxy configs

<details>
  <summary><code>PUT</code> <code><b>/{stub_numeric_id}</b></code> <code>(updates stub by its resource-id-{stub_numeric_id} in the config)</code></summary>

##### Parameters

> | name              |  type     | data type      | description                         |
> |-------------------|-----------|----------------|-------------------------------------|
> | `stub_numeric_id` |  required | int ($int64)   | The specific stub numeric id        |

##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `201`         | `text/plain;charset=UTF-8`        | `Stub request index#<stub_numeric_id> updated successfully"`        |
> | `400`         | `application/json`                | `{"code":"400","message":"Bad Request"}`                            |
> | `405`         | `text/html;charset=utf-8`         | None                                                                |

##### Example cURL

> ```javascript
>  curl -X PUT -H "Content-Type: application/json" --data @put.json http://localhost:8889/0
> ```

</details>

<details>
  <summary><code>PUT</code> <code><b>/{uuid}</b></code> <code>(updates stub by its defined uuid property)</code></summary>

##### Parameters

> | name   |  type      | data type      | description                                          |
> |--------|------------|----------------|------------------------------------------------------|
> | `uuid` |  required  | string         | The specific stub unique idendifier                  |

##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `201`         | `text/plain;charset=UTF-8`        | `Stub request uuid#<uuid> updated successfully`                     |
> | `400`         | `application/json`                | `{"code":"400","message":"Bad Request"}`                            |
> | `405`         | `text/html;charset=utf-8`         | None                                                                |

##### Example cURL

> ```javascript
>  curl -X PUT -H "Content-Type: application/json" --data @put.json http://localhost:8889/some-unique-uuid-string
> ```

</details>

<details>
  <summary><code>PUT</code> <code><b>/proxy-config/default</b></code> <code>(updates <b>default</b> proxy-config)</code></summary>

##### Parameters

> None

##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `201`         | `text/plain;charset=UTF-8`        | `Proxy config uuid#default updated successfully`                    |
> | `400`         | `application/json`                | `{"code":"400","message":"Bad Request"}`                            |
> | `405`         | `text/html;charset=utf-8`         | None                                                                |

##### Example cURL

> ```javascript
>  curl -X PUT -H "Content-Type: application/json" --data @put.json http://localhost:8889/proxy-config/default
> ```

</details>

<details>
  <summary><code>PUT</code> <code><b>/proxy-config/{uuid}</b></code> <code>(updates proxy-config by its uuid property)</code></summary>

##### Parameters

> | name   |  type      | data type      | description                                                  |
> |--------|------------|----------------|--------------------------------------------------------------|
> | `uuid` |  required  | string         | The specific proxy config unique idendifier                  |

##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `201`         | `text/plain;charset=UTF-8`        | `Proxy config uuid#<uuid> updated successfully`                     |
> | `400`         | `application/json`                | `{"code":"400","message":"Bad Request"}`                            |
> | `405`         | `text/html;charset=utf-8`         | None                                                                |

##### Example cURL

> ```javascript
>  curl -X PUT -H "Content-Type: application/json" --data @put.json http://localhost:8889/proxy-config/some-unique-uuid-string
> ```

</details>

------------------------------------------------------------------------------------------

#### Deleting existing stubs & proxy configs

<details>
  <summary><code>DELETE</code> <code><b>/</b></code> <code>(deletes all in-memory stub & proxy configs)</code></summary>

##### Parameters

> None

##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `text/plain;charset=UTF-8`        | `All in-memory YAML config was deleted successfully`                |

##### Example cURL

> ```javascript
>  curl -X DELETE -H "Content-Type: application/json" http://localhost:8889/
> ```

</details>

<details>
  <summary><code>DELETE</code> <code><b>/{stub_numeric_id}</b></code> <code>(deletes stub by its resource-id-{stub_numeric_id} in the config)</code></summary>

##### Parameters

> | name              |  type     | data type      | description                         |
> |-------------------|-----------|----------------|-------------------------------------|
> | `stub_numeric_id` |  required | int ($int64)   | The specific stub numeric id        |

##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `text/plain;charset=UTF-8`        | `Stub request index#<stub_numeric_id> deleted successfully`         |
> | `400`         | `application/json`                | `{"code":"400","message":"Bad Request"}`                            |

##### Example cURL

> ```javascript
>  curl -X DELETE -H "Content-Type: application/json" http://localhost:8889/0
> ```

</details>


<details>
  <summary><code>DELETE</code> <code><b>/{uuid}</b></code> <code>(updates stub by its defined uuid property)</code></summary>

##### Parameters

> | name   |  type      | data type      | description                                          |
> |--------|------------|----------------|------------------------------------------------------|
> | `uuid` |  required  | string         | The specific stub unique idendifier                  |


##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `text/plain;charset=UTF-8`        | `Stub request uuid#<uuid> deleted successfully`                     |
> | `400`         | `application/json`                | `{"code":"400","message":"Bad Request"}`                            |

##### Example cURL

> ```javascript
>  curl -X DELETE -H "Content-Type: application/json" http://localhost:8889/some-unique-uuid-string
> ```

</details>


<details>
  <summary><code>DELETE</code> <code><b>/proxy-config/{uuid}</b></code> <code>(deletes proxy-config by its uuid property)</code></summary>

##### Parameters

> | name   |  type      | data type      | description                                                  |
> |--------|------------|----------------|--------------------------------------------------------------|
> | `uuid` |  required  | string         | The specific proxy config unique idendifier                  |

##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `text/plain;charset=UTF-8`        | `Proxy config uuid#<uuid> deleted successfully`                     |
> | `400`         | `application/json`                | `{"code":"400","message":"Bad Request"}`                            |

##### Example cURL

> ```javascript
>  curl -X DELETE -H "Content-Type: application/json" http://localhost:8889/proxy-config/some-unique-uuid-string
> ```

</details>

------------------------------------------------------------------------------------------
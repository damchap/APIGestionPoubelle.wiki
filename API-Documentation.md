# API Usager
#### Get all usagers

```http
GET /api/usagers
```
#### Get usager by id

```http
GET /api/usagers/{id}
```
| Parameter  | Type     | Description                       |
|:-----------| :------- | :-------------------------------- |
| `idUsager` | `string` | **Required**. Your user id |

#### Create usager

```http
POST /api/usagers
```
| Parameter        | Type     | Description                       |
|:-----------------| :------- | :-------------------------------- |
| `idUsager`       | `string` | **Required**. Your user id |
| `nom`            | `string` | **Required**. Your user name |
| `prenom`         | `string` | **Required**. Your user surname |
| `adrRueUsager`   | `string` | **Required**. Your user street address |
| `cpUsager`       | `string` | **Required**. Your user postal code |
| `adrVilleUsager` | `string` | **Required**. Your user city |
| `login`          | `string` | **Required**. Your user city |
| `mdp`            | `string` | **Required**. Your user city |

#### Update usager

```http
PUT /api/usagers
```
| Parameter        | Type     | Description                       |
|:-----------------| :------- | :-------------------------------- |
| `idUsager`       | `string` | **Required**. Your user id |
| `nom`            | `string` | **Required**. Your user name |
| `prenom`         | `string` | **Required**. Your user surname |
| `adrRueUsager`   | `string` | **Required**. Your user street address |
| `cpUsager`       | `string` | **Required**. Your user postal code |
| `adrVilleUsager` | `string` | **Required**. Your user city |
| `login`          | `string` | **Required**. Your user city |
| `mdp`            | `string` | **Required**. Your user city |


#### Delete usager

```http
DELETE /api/usagers/{id}
```
| Parameter  | Type     | Description                       |
|:-----------| :------- | :-------------------------------- |
| `idUsager` | `string` | **Required**. Your user id |


# API Habitation
#### Get all habitation

```http
GET /api/habitation
```
#### Get habitation by id
```http
GET /api/habitation/{id}
```
| Parameter  | Type     | Description                       |
|:-----------| :------- | :-------------------------------- |
| `idHabitation` | `string` | **Required**. Your user id |

#### Get habitation by id usager
```http
GET /api/habitation/usager/{id}
```
| Parameter  | Type     | Description                       |
|:-----------| :------- | :-------------------------------- |
| `idUsager` | `string` | **Required**. Your user id |

#### Create Habitation

```http
POST /api/Habitation
```
| Parameter        | Type     | Description                       |
|:-----------------| :------- | :-------------------------------- |
| `idHabitation`       | `string` | **Required**. Your user id |
| `adrRueHab`   | `string` | **Required**. Your House street address |
| `nbPersonne`       | `int` | **Required**. number leaves in your house  |
| `Usager` | `Usager` | **Required**. Your usager Object |
| `adrVilleUsager` | `string` | **Required**. Your house city |
| `cpHabitation`       | `string` | **Required**. Your house postal code |

#### Update Habitation

```http
POST /api/Habitation/{id}
```
| Parameter        | Type     | Description                       |
|:-----------------| :------- | :-------------------------------- |
| `idHabitation`       | `string` | **Required**. Your user id |
| `adrRueHab`   | `string` | **Required**. Your House street address |
| `nbPersonne`       | `int` | **Required**. number leaves in your house  |
| `Usager` | `Usager` | **Required**. Your usager Object |
| `adrVilleUsager` | `string` | **Required**. Your house city |
| `cpHabitation`       | `string` | **Required**. Your house postal code |


#### Delete Habitation

```http
DELETE /api/Habitation/{id}
```
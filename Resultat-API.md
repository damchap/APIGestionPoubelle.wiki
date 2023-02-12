
# Result

## Test Usager API

### Test **GET** `/api/usagers`
return all usagers
```http
GET /api/usagers HTTP/1.1
HEADERS Content-Type: application/json
RESPONSE 
[
	{
		"idUsager": "usag1",
		"nom": "Chapart",
		"prenom": "Damien",
		"adrRueUsager": "rue bonjour",
		"cpUsager": "29200",
		"adrVilleUsager": "brest",
		"login": "damchap",
		"mdp": "111",
		"lesHabitations": [
			{
				"idHabitation": "hab1",
				"adrRueHab": "18, Hameau de Pentrez",
				"cpHab": "29550",
				"adrVilleHab": "Saint-Nic",
				"nbPersonne": 2,
				"lesPoubelles": [
					{
						"idPoubelle": "pb1",
						"nature": {
							"idTypeDechet": "V",
							"libelle": "verre recyclable",
							"tarif": 0.1156
						},
						"idHabitation": "hab1",
						"lesLevees": [
							{
								"idLevee": 1,
								"laDate": "2015-07-14T22:00:00.000+00:00",
								"poids": 5.0,
								"idPoubelle": "pb1"
							},
							{
								"idLevee": 5,
								"laDate": "2015-07-16T22:00:00.000+00:00",
								"poids": 12.5,
								"idPoubelle": "pb1"
							},
							{
								"idLevee": 7,
								"laDate": "2015-07-16T22:00:00.000+00:00",
								"poids": 12.5,
								"idPoubelle": "pb1"
							},
							{
								"idLevee": 9,
								"laDate": "2016-07-16T22:00:00.000+00:00",
								"poids": 12.5,
								"idPoubelle": "pb1"
							},
							{
								"idLevee": 11,
								"laDate": "2017-07-16T22:00:00.000+00:00",
								"poids": 12.5,
								"idPoubelle": "pb1"
							},
							{
								"idLevee": 13,
								"laDate": "2016-07-16T22:00:00.000+00:00",
								"poids": 12.5,
								"idPoubelle": "pb1"
							},
							{
								"idLevee": 15,
								"laDate": "2017-07-16T22:00:00.000+00:00",
								"poids": 12.5,
								"idPoubelle": "pb1"
							},
							{
								"idLevee": 17,
								"laDate": "2016-07-16T22:00:00.000+00:00",
								"poids": 12.5,
								"idPoubelle": "pb1"
							},
							{
								"idLevee": 19,
								"laDate": "2017-07-16T22:00:00.000+00:00",
								"poids": 12.5,
								"idPoubelle": "pb1"
							},
							{
								"idLevee": 21,
								"laDate": "2019-07-07T22:00:00.000+00:00",
								"poids": 7.0,
								"idPoubelle": "pb1"
							},
							{
								"idLevee": 23,
								"laDate": "2019-09-08T22:00:00.000+00:00",
								"poids": 7.0,
								"idPoubelle": "pb1"
							}
						]
					},
					{
						"idPoubelle": "pb2",
						"nature": {
							"idTypeDechet": "R",
							"libelle": "déchets recyclables",
							"tarif": 0.251
						},
						"idHabitation": "hab1",
						"lesLevees": [
							{
								"idLevee": 4,
								"laDate": "2015-07-16T22:00:00.000+00:00",
								"poids": 15.0,
								"idPoubelle": "pb2"
							},
							{
								"idLevee": 6,
								"laDate": "2015-07-16T22:00:00.000+00:00",
								"poids": 2.0,
								"idPoubelle": "pb2"
							},
							{
								"idLevee": 8,
								"laDate": "2015-07-16T22:00:00.000+00:00",
								"poids": 2.0,
								"idPoubelle": "pb2"
							},
							{
								"idLevee": 10,
								"laDate": "2016-07-16T22:00:00.000+00:00",
								"poids": 2.0,
								"idPoubelle": "pb2"
							},
							{
								"idLevee": 12,
								"laDate": "2017-07-16T22:00:00.000+00:00",
								"poids": 2.0,
								"idPoubelle": "pb2"
							},
							{
								"idLevee": 14,
								"laDate": "2016-07-16T22:00:00.000+00:00",
								"poids": 2.0,
								"idPoubelle": "pb2"
							},
							{
								"idLevee": 16,
								"laDate": "2017-07-16T22:00:00.000+00:00",
								"poids": 2.0,
								"idPoubelle": "pb2"
							},
							{
								"idLevee": 18,
								"laDate": "2016-07-16T22:00:00.000+00:00",
								"poids": 2.0,
								"idPoubelle": "pb2"
							},
							{
								"idLevee": 20,
								"laDate": "2017-07-16T22:00:00.000+00:00",
								"poids": 2.0,
								"idPoubelle": "pb2"
							},
							{
								"idLevee": 22,
								"laDate": "2019-09-18T22:00:00.000+00:00",
								"poids": 10.0,
								"idPoubelle": "pb2"
							}
						]
					},
					{
						"idPoubelle": "pb5",
						"nature": {
							"idTypeDechet": "C",
							"libelle": "déchets classiques",
							"tarif": 0.1556
						},
						"idHabitation": "hab1",
						"lesLevees": [
							{
								"idLevee": 25,
								"laDate": "2019-09-05T22:00:00.000+00:00",
								"poids": 12.5,
								"idPoubelle": "pb5"
							},
							{
								"idLevee": 26,
								"laDate": "2019-09-26T22:00:00.000+00:00",
								"poids": 14.0,
								"idPoubelle": "pb5"
							}
						]
					}
				],
				"lesFactures": [
					{
						"idFacture": 7,
						"moisF": 7,
						"anF": 2015,
						"nomFacture": "hab1-usag1-Facture-juillet-2015.pdf",
						"idhabitation": "hab1"
					},
					{
						"idFacture": 13,
						"moisF": 7,
						"anF": 2016,
						"nomFacture": "hab1-usag1-Facture-juillet-2016.pdf",
						"idhabitation": "hab1"
					},
					{
						"idFacture": 160,
						"moisF": 9,
						"anF": 2020,
						"nomFacture": "hab1-usag1-Facture-septembre-2020.pdf",
						"idhabitation": "hab1"
					},
					{
						"idFacture": 163,
						"moisF": 9,
						"anF": 2019,
						"nomFacture": "hab1-usag1-Facture-septembre-2019.pdf",
						"idhabitation": "hab1"
					}
				]
			},
			{
				"idHabitation": "hab3",
				"adrRueHab": "Kerbolé",
				"cpHab": "29150",
				"adrVilleHab": "Cast",
				"nbPersonne": 2,
				"lesPoubelles": [],
				"lesFactures": [
					{
						"idFacture": 9,
						"moisF": 7,
						"anF": 2015,
						"nomFacture": "hab3-usag1-Facture-juillet-2015.pdf",
						"idhabitation": "hab3"
					},
					{
						"idFacture": 15,
						"moisF": 7,
						"anF": 2016,
						"nomFacture": "hab3-usag1-Facture-juillet-2016.pdf",
						"idhabitation": "hab3"
					},
					{
						"idFacture": 162,
						"moisF": 9,
						"anF": 2020,
						"nomFacture": "hab3-usag1-Facture-septembre-2020.pdf",
						"idhabitation": "hab3"
					},
					{
						"idFacture": 165,
						"moisF": 9,
						"anF": 2019,
						"nomFacture": "hab3-usag1-Facture-septembre-2019.pdf",
						"idhabitation": "hab3"
					}
				]
			}
		]
	},
	{
		"idUsager": "usag2",
		"nom": "Toscer",
		"prenom": "Claude",
		"adrRueUsager": "",
		"cpUsager": "",
		"adrVilleUsager": "",
		"login": "toscer",
		"mdp": "222",
		"lesHabitations": [
			{
				"idHabitation": "hab2",
				"adrRueHab": "Quai Carnot",
				"cpHab": "29150",
				"adrVilleHab": "Châteaulin",
				"nbPersonne": 1,
				"lesPoubelles": [
					{
						"idPoubelle": "pb3",
						"nature": {
							"idTypeDechet": "R",
							"libelle": "déchets recyclables",
							"tarif": 0.251
						},
						"idHabitation": "hab2",
						"lesLevees": []
					},
					{
						"idPoubelle": "pb4",
						"nature": {
							"idTypeDechet": "V",
							"libelle": "verre recyclable",
							"tarif": 0.1156
						},
						"idHabitation": "hab2",
						"lesLevees": []
					},
					{
						"idPoubelle": "pb6",
						"nature": {
							"idTypeDechet": "C",
							"libelle": "déchets classiques",
							"tarif": 0.1556
						},
						"idHabitation": "hab2",
						"lesLevees": []
					}
				],
				"lesFactures": [
					{
						"idFacture": 8,
						"moisF": 7,
						"anF": 2015,
						"nomFacture": "hab2-usag2-Facture-juillet-2015.pdf",
						"idhabitation": "hab2"
					},
					{
						"idFacture": 14,
						"moisF": 7,
						"anF": 2016,
						"nomFacture": "hab2-usag2-Facture-juillet-2016.pdf",
						"idhabitation": "hab2"
					},
					{
						"idFacture": 161,
						"moisF": 9,
						"anF": 2020,
						"nomFacture": "hab2-usag2-Facture-septembre-2020.pdf",
						"idhabitation": "hab2"
					},
					{
						"idFacture": 164,
						"moisF": 9,
						"anF": 2019,
						"nomFacture": "hab2-usag2-Facture-septembre-2019.pdf",
						"idhabitation": "hab2"
					}
				]
			}
		]
	},
	{
		"idUsager": "usag3",
		"nom": "Le Dall",
		"prenom": "Patrick",
		"adrRueUsager": "",
		"cpUsager": "",
		"adrVilleUsager": "",
		"login": "ledall",
		"mdp": "333",
		"lesHabitations": []
	},
	{
		"idUsager": "usag4",
		"nom": "Dupont",
		"prenom": "Laurent",
		"adrRueUsager": "19, rue du général de Gaulle",
		"cpUsager": "29150",
		"adrVilleUsager": "Plomodiern",
		"login": "dupont",
		"mdp": "444",
		"lesHabitations": []
	},
	{
		"idUsager": "usag5",
		"nom": "test",
		"prenom": "test",
		"adrRueUsager": "19, rue du général de Gaulle",
		"cpUsager": "34543",
		"adrVilleUsager": "Plomodiern",
		"login": "dupont",
		"mdp": "444",
		"lesHabitations": []
	}
]
```

### Test **GET** `/api/usagers/{id}`
return usager by id

```http
GET /api/usager/usag5 HTTP/1.1
HEADERS Content-Type: application/json
RESPONSE
{
    "idUsager":"usag5",
    "nom":"test",
    "prenom":"test",
    "adrRueUsager":"19, rue du général de Gaulle",
    "cpUsager":"34543",
    "adrVilleUsager":"Plomodiern",
    "login":"dupont",
    "mdp":"444",
    "lesHabitations":[]
}
```

### Test **POST** `/api/usagers`
create a new usager
```http
POST /api/usagers HTTP/1.1
HEADERS Content-Type: application/json
BODY
{
    "idUsager":"usag5",
    "nom":"test",
    "prenom":"test",
    "adrRueUsager":"19, rue du général de Gaulle",
    "cpUsager":"34543",
    "adrVilleUsager":"Plomodiern",
    "login":"dupont",
    "mdp":"444",
    "lesHabitations":[]
}
RESPONSE 201 Created
```

### Test **PUT** `/api/usagers/{id}`
Update an usager
```http
PUT /api/usagers/usag5 HTTP/1.1
HEADERS Content-Type: application/json
BODY
{
    "nom":"test",
    "prenom":"test",
    "adrRueUsager":"19, rue du général de Gaulle",
    "cpUsager":"34543",
    "adrVilleUsager":"Plomodiern",
    "login":"dupont",
    "mdp":"444",
    "lesHabitations":[]
}
RESPONSE 200 OK
```


### Test **DELETE** `/api/usagers/{id}`

```http
DELETE /api/usagers/usag5 HTTP/1.1
HEADERS Content-Type: application/json
RESPONSE 200 OK
```

## Test Habitation API

### Test **GET** `/api/habitations`
return all habitation

```http
GET /api/habitations HTTP/1.1
HEADERS Content-Type: application/json
RESPONSE
[
	{
		"idHabitation": "hab1",
		"adrRueHab": "18, Hameau de Pentrez",
		"cpHab": "29550",
		"adrVilleHab": "Saint-Nic",
		"nbPersonne": 2,
		"lesPoubelles": [
			{
				"idPoubelle": "pb1",
				"nature": {
					"idTypeDechet": "V",
					"libelle": "verre recyclable",
					"tarif": 0.1156
				},
				"idHabitation": "hab1",
				"lesLevees": [
					{
						"idLevee": 1,
						"laDate": "2015-07-14T22:00:00.000+00:00",
						"poids": 5.0,
						"idPoubelle": "pb1"
					},
					{
						"idLevee": 5,
						"laDate": "2015-07-16T22:00:00.000+00:00",
						"poids": 12.5,
						"idPoubelle": "pb1"
					},
					{
						"idLevee": 7,
						"laDate": "2015-07-16T22:00:00.000+00:00",
						"poids": 12.5,
						"idPoubelle": "pb1"
					},
					{
						"idLevee": 9,
						"laDate": "2016-07-16T22:00:00.000+00:00",
						"poids": 12.5,
						"idPoubelle": "pb1"
					},
					{
						"idLevee": 11,
						"laDate": "2017-07-16T22:00:00.000+00:00",
						"poids": 12.5,
						"idPoubelle": "pb1"
					},
					{
						"idLevee": 13,
						"laDate": "2016-07-16T22:00:00.000+00:00",
						"poids": 12.5,
						"idPoubelle": "pb1"
					},
					{
						"idLevee": 15,
						"laDate": "2017-07-16T22:00:00.000+00:00",
						"poids": 12.5,
						"idPoubelle": "pb1"
					},
					{
						"idLevee": 17,
						"laDate": "2016-07-16T22:00:00.000+00:00",
						"poids": 12.5,
						"idPoubelle": "pb1"
					},
					{
						"idLevee": 19,
						"laDate": "2017-07-16T22:00:00.000+00:00",
						"poids": 12.5,
						"idPoubelle": "pb1"
					},
					{
						"idLevee": 21,
						"laDate": "2019-07-07T22:00:00.000+00:00",
						"poids": 7.0,
						"idPoubelle": "pb1"
					},
					{
						"idLevee": 23,
						"laDate": "2019-09-08T22:00:00.000+00:00",
						"poids": 7.0,
						"idPoubelle": "pb1"
					}
				]
			},
			{
				"idPoubelle": "pb2",
				"nature": {
					"idTypeDechet": "R",
					"libelle": "déchets recyclables",
					"tarif": 0.251
				},
				"idHabitation": "hab1",
				"lesLevees": [
					{
						"idLevee": 4,
						"laDate": "2015-07-16T22:00:00.000+00:00",
						"poids": 15.0,
						"idPoubelle": "pb2"
					},
					{
						"idLevee": 6,
						"laDate": "2015-07-16T22:00:00.000+00:00",
						"poids": 2.0,
						"idPoubelle": "pb2"
					},
					{
						"idLevee": 8,
						"laDate": "2015-07-16T22:00:00.000+00:00",
						"poids": 2.0,
						"idPoubelle": "pb2"
					},
					{
						"idLevee": 10,
						"laDate": "2016-07-16T22:00:00.000+00:00",
						"poids": 2.0,
						"idPoubelle": "pb2"
					},
					{
						"idLevee": 12,
						"laDate": "2017-07-16T22:00:00.000+00:00",
						"poids": 2.0,
						"idPoubelle": "pb2"
					},
					{
						"idLevee": 14,
						"laDate": "2016-07-16T22:00:00.000+00:00",
						"poids": 2.0,
						"idPoubelle": "pb2"
					},
					{
						"idLevee": 16,
						"laDate": "2017-07-16T22:00:00.000+00:00",
						"poids": 2.0,
						"idPoubelle": "pb2"
					},
					{
						"idLevee": 18,
						"laDate": "2016-07-16T22:00:00.000+00:00",
						"poids": 2.0,
						"idPoubelle": "pb2"
					},
					{
						"idLevee": 20,
						"laDate": "2017-07-16T22:00:00.000+00:00",
						"poids": 2.0,
						"idPoubelle": "pb2"
					},
					{
						"idLevee": 22,
						"laDate": "2019-09-18T22:00:00.000+00:00",
						"poids": 10.0,
						"idPoubelle": "pb2"
					}
				]
			},
			{
				"idPoubelle": "pb5",
				"nature": {
					"idTypeDechet": "C",
					"libelle": "déchets classiques",
					"tarif": 0.1556
				},
				"idHabitation": "hab1",
				"lesLevees": [
					{
						"idLevee": 25,
						"laDate": "2019-09-05T22:00:00.000+00:00",
						"poids": 12.5,
						"idPoubelle": "pb5"
					},
					{
						"idLevee": 26,
						"laDate": "2019-09-26T22:00:00.000+00:00",
						"poids": 14.0,
						"idPoubelle": "pb5"
					}
				]
			}
		],
		"lesFactures": [
			{
				"idFacture": 7,
				"moisF": 7,
				"anF": 2015,
				"nomFacture": "hab1-usag1-Facture-juillet-2015.pdf",
				"idhabitation": "hab1"
			},
			{
				"idFacture": 13,
				"moisF": 7,
				"anF": 2016,
				"nomFacture": "hab1-usag1-Facture-juillet-2016.pdf",
				"idhabitation": "hab1"
			},
			{
				"idFacture": 160,
				"moisF": 9,
				"anF": 2020,
				"nomFacture": "hab1-usag1-Facture-septembre-2020.pdf",
				"idhabitation": "hab1"
			},
			{
				"idFacture": 163,
				"moisF": 9,
				"anF": 2019,
				"nomFacture": "hab1-usag1-Facture-septembre-2019.pdf",
				"idhabitation": "hab1"
			}
		]
	},
	{
		"idHabitation": "hab2",
		"adrRueHab": "Quai Carnot",
		"cpHab": "29150",
		"adrVilleHab": "Châteaulin",
		"nbPersonne": 1,
		"lesPoubelles": [
			{
				"idPoubelle": "pb3",
				"nature": {
					"idTypeDechet": "R",
					"libelle": "déchets recyclables",
					"tarif": 0.251
				},
				"idHabitation": "hab2",
				"lesLevees": []
			},
			{
				"idPoubelle": "pb4",
				"nature": {
					"idTypeDechet": "V",
					"libelle": "verre recyclable",
					"tarif": 0.1156
				},
				"idHabitation": "hab2",
				"lesLevees": []
			},
			{
				"idPoubelle": "pb6",
				"nature": {
					"idTypeDechet": "C",
					"libelle": "déchets classiques",
					"tarif": 0.1556
				},
				"idHabitation": "hab2",
				"lesLevees": []
			}
		],
		"lesFactures": [
			{
				"idFacture": 8,
				"moisF": 7,
				"anF": 2015,
				"nomFacture": "hab2-usag2-Facture-juillet-2015.pdf",
				"idhabitation": "hab2"
			},
			{
				"idFacture": 14,
				"moisF": 7,
				"anF": 2016,
				"nomFacture": "hab2-usag2-Facture-juillet-2016.pdf",
				"idhabitation": "hab2"
			},
			{
				"idFacture": 161,
				"moisF": 9,
				"anF": 2020,
				"nomFacture": "hab2-usag2-Facture-septembre-2020.pdf",
				"idhabitation": "hab2"
			},
			{
				"idFacture": 164,
				"moisF": 9,
				"anF": 2019,
				"nomFacture": "hab2-usag2-Facture-septembre-2019.pdf",
				"idhabitation": "hab2"
			}
		]
	},
	{
		"idHabitation": "hab3",
		"adrRueHab": "Kerbolé",
		"cpHab": "29150",
		"adrVilleHab": "Cast",
		"nbPersonne": 2,
		"lesPoubelles": [],
		"lesFactures": [
			{
				"idFacture": 9,
				"moisF": 7,
				"anF": 2015,
				"nomFacture": "hab3-usag1-Facture-juillet-2015.pdf",
				"idhabitation": "hab3"
			},
			{
				"idFacture": 15,
				"moisF": 7,
				"anF": 2016,
				"nomFacture": "hab3-usag1-Facture-juillet-2016.pdf",
				"idhabitation": "hab3"
			},
			{
				"idFacture": 162,
				"moisF": 9,
				"anF": 2020,
				"nomFacture": "hab3-usag1-Facture-septembre-2020.pdf",
				"idhabitation": "hab3"
			},
			{
				"idFacture": 165,
				"moisF": 9,
				"anF": 2019,
				"nomFacture": "hab3-usag1-Facture-septembre-2019.pdf",
				"idhabitation": "hab3"
			}
		]
	}
]
```

### Test **GET** `/api/habitations/{id}`
return a habitation with the id
```http
GET /api/habitations/hab1 HTTP/1.1
HEADERS Content-Type: application/json
RESPONSE
{
	"idHabitation": "hab1",
	"adrRueHab": "18, Hameau de Pentrez",
	"cpHab": "29550",
	"adrVilleHab": "Saint-Nic",
	"nbPersonne": 2,
	"lesPoubelles": [
		{
			"idPoubelle": "pb1",
			"nature": {
				"idTypeDechet": "V",
				"libelle": "verre recyclable",
				"tarif": 0.1156
			},
			"idHabitation": "hab1",
			"lesLevees": [
				{
					"idLevee": 1,
					"laDate": "2015-07-14T22:00:00.000+00:00",
					"poids": 5.0,
					"idPoubelle": "pb1"
				},
				{
					"idLevee": 5,
					"laDate": "2015-07-16T22:00:00.000+00:00",
					"poids": 12.5,
					"idPoubelle": "pb1"
				},
				{
					"idLevee": 7,
					"laDate": "2015-07-16T22:00:00.000+00:00",
					"poids": 12.5,
					"idPoubelle": "pb1"
				},
				{
					"idLevee": 9,
					"laDate": "2016-07-16T22:00:00.000+00:00",
					"poids": 12.5,
					"idPoubelle": "pb1"
				},
				{
					"idLevee": 11,
					"laDate": "2017-07-16T22:00:00.000+00:00",
					"poids": 12.5,
					"idPoubelle": "pb1"
				},
				{
					"idLevee": 13,
					"laDate": "2016-07-16T22:00:00.000+00:00",
					"poids": 12.5,
					"idPoubelle": "pb1"
				},
				{
					"idLevee": 15,
					"laDate": "2017-07-16T22:00:00.000+00:00",
					"poids": 12.5,
					"idPoubelle": "pb1"
				},
				{
					"idLevee": 17,
					"laDate": "2016-07-16T22:00:00.000+00:00",
					"poids": 12.5,
					"idPoubelle": "pb1"
				},
				{
					"idLevee": 19,
					"laDate": "2017-07-16T22:00:00.000+00:00",
					"poids": 12.5,
					"idPoubelle": "pb1"
				},
				{
					"idLevee": 21,
					"laDate": "2019-07-07T22:00:00.000+00:00",
					"poids": 7.0,
					"idPoubelle": "pb1"
				},
				{
					"idLevee": 23,
					"laDate": "2019-09-08T22:00:00.000+00:00",
					"poids": 7.0,
					"idPoubelle": "pb1"
				}
			]
		},
		{
			"idPoubelle": "pb2",
			"nature": {
				"idTypeDechet": "R",
				"libelle": "déchets recyclables",
				"tarif": 0.251
			},
			"idHabitation": "hab1",
			"lesLevees": [
				{
					"idLevee": 4,
					"laDate": "2015-07-16T22:00:00.000+00:00",
					"poids": 15.0,
					"idPoubelle": "pb2"
				},
				{
					"idLevee": 6,
					"laDate": "2015-07-16T22:00:00.000+00:00",
					"poids": 2.0,
					"idPoubelle": "pb2"
				},
				{
					"idLevee": 8,
					"laDate": "2015-07-16T22:00:00.000+00:00",
					"poids": 2.0,
					"idPoubelle": "pb2"
				},
				{
					"idLevee": 10,
					"laDate": "2016-07-16T22:00:00.000+00:00",
					"poids": 2.0,
					"idPoubelle": "pb2"
				},
				{
					"idLevee": 12,
					"laDate": "2017-07-16T22:00:00.000+00:00",
					"poids": 2.0,
					"idPoubelle": "pb2"
				},
				{
					"idLevee": 14,
					"laDate": "2016-07-16T22:00:00.000+00:00",
					"poids": 2.0,
					"idPoubelle": "pb2"
				},
				{
					"idLevee": 16,
					"laDate": "2017-07-16T22:00:00.000+00:00",
					"poids": 2.0,
					"idPoubelle": "pb2"
				},
				{
					"idLevee": 18,
					"laDate": "2016-07-16T22:00:00.000+00:00",
					"poids": 2.0,
					"idPoubelle": "pb2"
				},
				{
					"idLevee": 20,
					"laDate": "2017-07-16T22:00:00.000+00:00",
					"poids": 2.0,
					"idPoubelle": "pb2"
				},
				{
					"idLevee": 22,
					"laDate": "2019-09-18T22:00:00.000+00:00",
					"poids": 10.0,
					"idPoubelle": "pb2"
				}
			]
		},
		{
			"idPoubelle": "pb5",
			"nature": {
				"idTypeDechet": "C",
				"libelle": "déchets classiques",
				"tarif": 0.1556
			},
			"idHabitation": "hab1",
			"lesLevees": [
				{
					"idLevee": 25,
					"laDate": "2019-09-05T22:00:00.000+00:00",
					"poids": 12.5,
					"idPoubelle": "pb5"
				},
				{
					"idLevee": 26,
					"laDate": "2019-09-26T22:00:00.000+00:00",
					"poids": 14.0,
					"idPoubelle": "pb5"
				}
			]
		}
	],
	"lesFactures": [
		{
			"idFacture": 7,
			"moisF": 7,
			"anF": 2015,
			"nomFacture": "hab1-usag1-Facture-juillet-2015.pdf",
			"idhabitation": "hab1"
		},
		{
			"idFacture": 13,
			"moisF": 7,
			"anF": 2016,
			"nomFacture": "hab1-usag1-Facture-juillet-2016.pdf",
			"idhabitation": "hab1"
		},
		{
			"idFacture": 160,
			"moisF": 9,
			"anF": 2020,
			"nomFacture": "hab1-usag1-Facture-septembre-2020.pdf",
			"idhabitation": "hab1"
		},
		{
			"idFacture": 163,
			"moisF": 9,
			"anF": 2019,
			"nomFacture": "hab1-usag1-Facture-septembre-2019.pdf",
			"idhabitation": "hab1"
		}
	]
}
```


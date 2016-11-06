# Definición del API

Definicion del API de colmena. Mostrar un ejemplo del JSON retornado.

## Categories

### Todas las categorías
* URL: `/api/category`
* Response: JSON array
* Verbo: Get
    
```
[ 
    {
        "id": string,
        "name": string,
    },
    ...
]
```

### Ejemplo de respuesta:

```
[
  {
    "_id": "581e81332270e47be32bb4b1",
    "name": "Cerrajería"
  },
  {
    "_id": "581e81cd2270e47be32bb4b2",
    "name": "Fontanería"
  },
  {
    "_id": "581e82642270e47be32bb4b3",
    "name": "Mecánica"
  },
  {
    "_id": "581e82822270e47be32bb4b4",
    "name": "Electricista"
  }
]
```

### Una categoría
* URL: `/api/category/:id`
* Verbo: Get
* Response: JSON object
    
```
{
    "id": string,
    "name": string,
    "__v": int
}
```

### Ejemplo de respuesta:

```
{
  "_id": "581e81332270e47be32bb4b1",
  "name": "Cerrajería",
  "__v": 0
}
```
### Búsqueda de prestadores de servicio una categoría
* URL: `/search/:id`
* Verbo: Get
* Response: JSON array
    
```
{
    "id": string,
    "contact": string,
    "username" : string,
    "name" : string,
    "__v" : int,
    "active" : boolean,
    "categories" : array[string],
    "skills" : array[string]
}
```

### Ejemplo de respuesta:

```
[
  {
    "_id": "581e9be7070bcd11a3cbb66a",
    "contact": "Call me at 22334455",
    "username": "elReyFulano",
    "name": "Fulano de Tal",
    "__v": 0,
    "active": false,
    "categories": [
      "581e81cd2270e47be32bb4b2"
    ],
    "skills": []
  }
]
```

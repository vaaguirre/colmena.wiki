# Definición del API

Definicion del API de colmena. Mostrar un ejemplo del JSON retornado.

## Categories

### Todas las categorías
* URL: `/categories`
* Response: JSON array
    
```
[ 
    {
        "id": string,
        "name": string,
    },
    ...
]
```

### Una categoría
* URL: `/categories/:id`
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

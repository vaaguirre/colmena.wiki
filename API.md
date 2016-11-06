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
* Response: JSON object
    
```
{
    "id": string,
    "name": string,
}
```

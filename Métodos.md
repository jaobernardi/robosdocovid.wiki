> Scope - https://api.robocovid.app/

## Respostas
Toda requisição à API retornará um objeto JSON com o seguinte formato:
```js
{
    "status": 200, // Status HTTP 
    "message": "OK", // Descrição do erro, se houver.
    "error": false, // Retornará true quando houver erro
    //Se houverem outras informações, elas serão adicionadas ao objeto.
}
```

## Requisitar informações sobre local
### Método
> `POST /places/query/`
### Argumentos
> * `code` - String - Código IBGE (null para referenciar todo o território nacional)
### Respostas
> * `404 Not Found` Quando não houver nenhuma localidade com este código.
> * `405 Method Not Allowed` Quando a requisição não for com o método `POST`
> * `422 Unprocessable Entity` Quando qualquer argumento obrigatório estiver faltando ou não estiver em formato json ou form.
> * `200 OK`
```js
{
    "status": 200,
    "message": "OK",
    "error": false,
    "query": {
        "name": "Nome do local",
        "type": "Município, Estado, Distrito, ...",
        "state": "Retornará null se o tipo não for município.",
        "geojson": "Retornará um link com o geojson desta região."
        "data": {...} // Essa seção conterá os dados. Nem todas as regiões ofertam a mesma riqueza de informações,
    }                 // portanto os parâmetros nem sempre serão os mesmos.
}
```
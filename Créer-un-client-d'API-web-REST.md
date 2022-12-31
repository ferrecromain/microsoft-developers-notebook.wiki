## Introduction

En tant que développeur, lorsque nous sommes amenés à communiquer avec des API web, il nous est recommandé de créer des **clients** d'API. Ils permettent d'isoler la *logique d'interaction* des *processus métier*, et donc d'éviter la répétition de code qui est souvent source d'erreurs.

Nous allons voir ici comment concevoir un client d'API [REST](https://fr.wikipedia.org/wiki/Representational_state_transfer) pourvu des simples opérations [CRUD](https://fr.wikipedia.org/wiki/CRUD).

## Définition des modèles de données et du squelette du client

Voici les différents modèles de transfert de données ou *Data Transfert Model (DTM)* que nous utiliserons :

```csharp
public class UserGetDtm
{
    [JsonPropertyName("id")]
    public int Id { get; set; }
    [JsonPropertyName("name")]
    public string Name { get; set; }
    [JsonPropertyName("email")]
    public string Email { get; set; }
}

public class UserPostDtm
{
    [JsonPropertyName("name")]
    public string Name { get; set; }
    [JsonPropertyName("email")]
    public string Email { get; set; }
}

public class UserPutDtm
{
    [JsonPropertyName("name")]
    public string Name { get; set; }
    [JsonPropertyName("email")]
    public string Email { get; set; }
}
```

> **ASTUCE** : Il est généralement recommandé de définir un modèle par opération, dans la mesure où nous ne souhaitons pas utiliser systématiquement les mêmes données.

Ensuite commençons à créer notre client. 
Il s'initialise avec une adresse menant vers une ressource, et se repose sur ```HttpClient``` pour effectuer des requêtes.

```csharp
public class ApiClient : IDisposable 
{
    private readonly HttpClient _httpClient;

    public ApiClient(Uri baseAddress)
    {
        _httpClient = new HttpClient()
        {
            BaseAddress = baseAddress
        };
    }

    public ApiClient(string baseAddress) : this(new Uri(baseAddress)) { }

    public void Dispose()
    {
        _httpClient.Dispose();
    }
}
```

## Implémentation des opérations CRUD

Nous utilisons ici des [méthodes générique](https://docs.microsoft.com/fr-fr/dotnet/csharp/programming-guide/generics/generic-methods) afin que chaque opération puisse être utilisée avec n'importe quel type de ressources.

* ```TKey``` : identificateur unique de la ressource
* ```TDTM``` : modèle de transfert de donnée de la ressource

### Lecture

```csharp
public async Task<TDTM> GetAsync<TKey, TDTM>(TKey id) where TDTM : class
{
    return await GetAsync<TDTM>($"/{id}");
}

public async Task<TDTM> GetAsync<TDTM>(string pathAndQuery) where TDTM : class
{
    HttpResponseMessage response = await _httpClient.GetAsync(pathAndQuery);

    switch (response.StatusCode)
    {
        case HttpStatusCode.OK:
            return await response.Content.ReadFromJsonAsync<TDTM>();
        case HttpStatusCode.NotFound:
            return null;
        default:
            throw new NotSupportedException($"{nameof(HttpStatusCode)} : {response.StatusCode}");
    }
}
```

### Création

```csharp
public async Task<Uri> PostAsync<TDTM>(TDTM dto) where TDTM : class
{
    HttpResponseMessage response = await _httpClient.PostAsJsonAsync(string.Empty, dto);

    switch (response.StatusCode)
    {
        case HttpStatusCode.Created:
            return response.Headers.Location;
        default:
            throw new NotSupportedException($"{nameof(HttpStatusCode)} : {response.StatusCode}");
    }
}
```

### Suppression

```csharp
public async Task<bool> DeleteAsync<TKey>(TKey id)
{
    return await DeleteAsync($"/{id}");
}

public async Task<bool> DeleteAsync(string pathAndQuery)
{
    HttpResponseMessage response = await _httpClient.DeleteAsync(pathAndQuery);

    switch (response.StatusCode)
    {
        case HttpStatusCode.OK:
            return true;
        case HttpStatusCode.NotFound:
            return false;
        default:
            throw new NotSupportedException($"{nameof(HttpStatusCode)} : {response.StatusCode}");
    }
}
```

### Mise à jour

```csharp
public async Task<bool> PutAsync<TKey, TDTM>(TKey id, TDTM dto) where TDTM : class
{
    return await PutAsync($"/{id}", dto);
}

public async Task<bool> PutAsync<TDTM>(string pathAndQuery, TDTM dto) where TDTM : class
{
    HttpResponseMessage response = await _httpClient.PutAsJsonAsync(pathAndQuery, dto);

    switch (response.StatusCode)
    {
        case HttpStatusCode.NotFound:
            return false;
        case HttpStatusCode.NoContent:
            return true;
        default:
            throw new NotSupportedException($"{nameof(HttpStatusCode)} : {response.StatusCode}");
    }
}
```

## Exemple d'utilisation

Afin d'illustrer grossièrement la manipulation de ce client, nous pouvons par exemple écrire le code suivant :

```csharp
using (ApiClient usersClient = new ApiClient("https://localhost:5000/api/users"))
{
    Uri uri = await usersClient.PostAsync(new UserPostDtm()
    {
        Name = "John Doe",
        Email = "john.doe@example.tld"
    });

    await usersClient.PutAsync(uri.PathAndQuery, new UserPutDtm()
    {
        Name = "James Bond",
        Email = "james.bond@example.tld"
    });

    await usersClient.GetAsync<UserGetDtm>(uri.PathAndQuery);

    await usersClient.DeleteAsync(uri);
}
```
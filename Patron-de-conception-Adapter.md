## Définition

Le patron de conception **adaptateur** (adapter) autorise l'interface (API) d'une classe existante, à être réutilisée par une autre classe pour fournir une autre interface. 
Il est souvent utilisé pour rendre des classes existantes compatibles entre elles sans modifier leurs codes.

## Exemple

Dans l'exemple ci-dessous, nous avons un client *HTTP* et un client *FTP* ayant chacun leur propre structure d'API. 
Nous souhaitons disposer d'une **API commune** à ces deux types de clients, pour les besoins de notre application.

> **NOTE** : Dans un soucis de simplicité, seul les mechanismes de téléchargement ont été adaptés

```csharp
/// <summary>
/// HTTP client adaptee
/// </summary>
public class HttpClient
{
    public void Get(string sourcePath, string destinationPath)
    {
        // Logic to get a file
    }
}

/// <summary>
/// FTP client adaptee
/// </summary>
public class FtpClient
{
    public void DownloadFile(string sourcePath, string destinationPath, bool removeOnRemote)
    {
        // Logic to get a file
    }
}

/// <summary>
/// Target
/// </summary>
public interface IClient
{
    void Download(string sourcePath, string destinationPath);
}

/// <summary>
/// HTTP Client Adapter 
/// </summary>
public class HttpClientAdapter : IClient
{
    private HttpClient _client { get; set; }

    public HttpClientAdapter()
    {
        _client = new HttpClient();
    }

    public void Download(string sourcePath, string destinationPath)
    {
        _client.Get(sourcePath, destinationPath);
    }
}

/// <summary>
/// FTP Client Adapter 
/// </summary>
public class FtpClientAdapter : IClient
{
    private FtpClient _client { get; set; }

    public FtpClientAdapter()
    {
        _client = new FtpClient();
    }

    public void Download(string sourcePath, string destinationPath)
    {
        _client.DownloadFile(sourcePath, destinationPath, false);
    }
}
```

Dans l'exemple ci dessous nous souhaitons télécharger un fichier de reporting depuis chaque serveur (représentant un département) d'une grande entreprise. Seulement tous les serveurs n'utilisent pas le même protocole :

```csharp
...
foreach(Server server in servers)
{
    IClient client;
    switch(server.type)
    {
        case Protocol.Ftp:
            client = new HttpClientAdapter();
            break;
        case Protocol.Http:
            client = new FtpClientAdapter();
            break;
        default:
            throw new NotImplementedException();
    }
    client.Download("/reporting/202006.xls", Path.Combine(Directory.GetCurrentDirectory(), server.Name));
}
...
```

Sans application du patron de conception, il aurait fallu spécifier pour chaque client : quelle méthode utiliser avec quels arguments et quelles logiques de gestion de chaque comportement.
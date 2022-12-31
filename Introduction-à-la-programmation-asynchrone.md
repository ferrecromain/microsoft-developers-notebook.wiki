## Définition

Il existe deux mécanismes principaux pour executer un groupe d'instructions : le synchronisme et l'[asynchronisme](https://fr.wikipedia.org/wiki/Syst%C3%A8me_asynchrone).

Dans une exécution **synchrone** toutes les opérations sont exécutées les unes à la suite des autres. Cela implique qu'une opération couteuse en termes de temps empêchera les opérations suivantes d'être exécutées 

Lors d'une execution **asynchrone**, les operations peuvent être exécutés en même temps, et permettent avant tout de limiter les blocages.

## Ecriture d'une fonction asynchrone

C# dans sa version 5 permet une écriture *simplifiée* des fonctions asynchrone, à l'aide du couple de sucres syntaxique **async/await** :
* ```async``` indique qu'une fonction est asynchrone. 
* ```await``` indique que l'exécution de la fonction est interrompue tant que l'instruction qui l'accompagne n'est pas terminée, et rend la main au code appelant. 

Lorsque l'on rend une méthode asynchrone, il y a un certain nombre de **conventions** à respecter :
* Le **nom** de la méthode doit être suffixé par ```Async```.
* La **signature** de la méthode doit inclure le modificateur ```async```
* Le **type de retour** doit être l'un d'entre eux :
    * ```Task<TResult>```, le code appelant s'attend à recevoir ```TResult```.
    * ```Task```, le code appelant s'attend à recevoir ```void```.
    * ```void```, ne peux pas être appelé avec le mot clé ```await```.
* Le **corps de la méthode** doit inclure au moins une expression ```await```

## Exemple

Nous avons deux méthodes ```OperationOneAsync``` et ```OperationTwoAsync``` que nous souhaitons executer, avec un temps optimisé :

```csharp
static async Task OperationOneAsync()
{
    Console.WriteLine($"{nameof(OperationOneAsync)} started");
    await Task.Delay(5000);
    Console.WriteLine($"{nameof(OperationOneAsync)} ended");
}

static async Task OperationTwoAsync()
{
    Console.WriteLine($"{nameof(OperationTwoAsync)} started");
    await Task.Delay(500);
    Console.WriteLine($"{nameof(OperationTwoAsync)} ended");
}
```

Grâce au principe de l'**asynchronisme**, nous pouvons en déduire le code suivant :

```csharp
static async Task Main(string[] args)
{
    Stopwatch sw = new Stopwatch();
    sw.Start();
    Task operationOne = OperationOneAsync();
    Task operationTwo = OperationTwoAsync();
    await operationOne;
    await operationTwo;
    sw.Stop();
    Console.WriteLine($"All operations finished in {sw.ElapsedMilliseconds}");
    Console.ReadKey();
}
```

Détaillons étapes par étapes l'exécution de ce programme :

1. A la ligne 5, nous exécutons la méthode ```OperationOneAsync``` dans laquelle nous rencontrons le mot clé ```await``` ce qui implique qu'**en même temps** :
    * Nous attendons que les 5 secondes soient écoulées avant de poursuivre son execution. 
    * Nous revenons à la méthode ```Main``` pour executer l'instruction suivante.
2. A la ligne 6, nous exécutons la méthode ```OperationTwoAsync``` dans laquelle nous rencontrons le mot clé ```await``` ce qui implique qu'**en même temps** :
    * Nous attendons que la demie seconde soit écoulée avant de poursuivre son execution. 
    * Nous revenons à la méthode ```Main``` pour executer l'instruction suivante.
3. A la ligne 7, nous rencontrons le mot clé ```await```, ce qui implique que nous attendons que la méthode ```OperationOneAsync``` soit terminée avant de poursuivre l'exécution de la méthode ```Main```.
4. A la ligne 8, Nous rencontrons le mot clé ```await```, ce qui implique que nous attendons que la méthode ```OperationTwoAsync``` soit terminée avant de poursuivre l'exécution de la méthode ```Main```. 
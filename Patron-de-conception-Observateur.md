## Définition

Ce patron de conception permet à un objet appelé *sujet* de gérer une liste de dépendances appelés *observateur*, et se charge de les notifier d’un changement d’état, basiquement en appelant une de leurs méthodes.

## Diagramme

```mermaid
classDiagram
    class IObserver {
        <<interface>>
        +Update(ISubject subjet)
    }

    class ISubject {
        <<interface>>
        +Subscribe(IObserver observer)
        +Notify()
    }

    class Observer {
        +Update(ISubject subject)
    }

    class Subject {
        -ICollection~IObserver~ observers
        +Subscribe(IObserver observer)
        +Unsubscribe(IObserver observer)
        +Notify()
    }

    Observer<|..IObserver
    Subject<|..ISubject
```

## Exemple

### Présentation

Un site de commerce en ligne contient un catalogue de produits à partir desquels les clients peuvent suivre l’évolution des prix en étant notifié par courriel.

Pour réaliser cette fonctionnalité, nous avons besoin de :
1. Deux interfaces ```IObserver``` et ```ISubject``` spécifiant les API pour respectivement un observateur et un sujet.
2. Une classe ```Product``` ayant le rôle de sujet. 
3. Une classe ```Customer``` ayant le rôle d’observateur.

### Implémentation

```csharp
interface IObserver
{
    void Update(ISubject subject);
}

interface ISubject
{
    void Subscribe(IObserver observer);
    void Unsubscribe(IObserver observer);
    void Notify();
}
```
```csharp
class Product : ISubject
{
    public string Name { get; set; }
    private double _price;
    public double Price 
    { 
        get
        {
            return _price;
        } 
        set
        {
            _price = value;
            Notify();
        }
    }
    List<IObserver> _observers = new List<IObserver>();
    public void Notify()
    {
        _observers.ForEach(x => x.Update(this));
    }

    public void Subscribe(IObserver observer)
    {
        _observers.Add(observer);
    }

    public void Unsubscribe(IObserver observer)
    {
        _observers.Remove(observer);
    }
}
```
```csharp
class Customer : IObserver
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string EmailAddress { get; set; }
    public void Update(ISubject subject)
    {
        switch(subject)
        {
            case Product product:
                EmailService.Send(
                    EmailAddress,
                    $"'{product.Name}' product infos updated !", 
                    $@"
A product you follow has been updated :
    * Name : '{product.Name}'
    * Price : {product.Price}");
                break;
            default:
                throw new NotImplementedException();
        }
    }
}
```

### Test

Deux clients (Bob et Alice) suivent l'évolution de prix d'une bicyclette. Nous nous assurons donc que leur méthode ```IObserver.Update``` est appellé une fois dès lors que le prix varie.

```csharp
[Fact]
public void Notify_WhenSubjectUpdated_ThenObserversNotified()
{
    // Arrange
    var bob = new Mock<IObserver>();
    var alice = new Mock<IObserver>();

    bob.Setup(p => p.Update(It.IsAny<ISubject>()));
    alice.Setup(p => p.Update(It.IsAny<ISubject>()));

    Product product = new Product() { Name = "Blue Bicycle", Price = 100 };

    product.Subscribe(bob.Object);
    product.Subscribe(alice.Object);
        
    // Act
    product.Price = 80;

    // Assert
    bob.Verify(p => p.Update(It.IsAny<ISubject>()), Times.Once);
    alice.Verify(p => p.Update(It.IsAny<ISubject>()), Times.Once);
}
```
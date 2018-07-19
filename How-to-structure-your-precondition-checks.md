# How to structure your precondition checks

## Customizing the parameter name, message, or exception

The main job of Light.GuardClauses is to validate your parameters, thus the assertions that start with `Must` always throw an exception that derives from `ArgumentException` (directly or indirectly) by default. You can customize the behavior to your liking.

Every assertion of Light.GuardClauses has an overload where you can pass in the `parameterName` and `message` of the exception. This allows you to customize the default exception:

```csharp
public class ConsoleWriter
{
    private readonly ConsoleColor _foregroundColor;

    public ConsoleWriter(ConsoleColor foregroundColor = ConsoleColor.Black)
    {
        _foreGroundColor = foregroundColor.MustBeValidEnumValue(parameterName: nameof(foregroundColor));     
    }
}
```

```csharp
public class Entity
{
    public Guid Id { get; }
    
    public Entity(Guid id) =>
        Id = id.MustNotBeEmpty(message: "You cannot create an entity with an empty GUID.");
}
```

However, you are not obligated to use `parameterName` or `message`. These are optional, and in my opinion it's perfectly fine to not use these in application development where code stays within your team.

The second overload allows you to throw your custom exception. To achieve that, you pass in a factory delegate that creates the exception instance:

```csharp
public class CustomerController : Controller
{
    private readonly ICustomerRepository _repo;
    
    public CustomerController(ICustomerRepository repo)
    {
        _repo = repo.MustNotBeNull(() => new StupidTeamMembersException("Who is the idiot that forgot to register ICustomerRepository with the DI container?"));
    }
}
```

Some of these overloads pass in the parameters that are checked, the factory delegate takes some parameters in these cases:

```csharp
public void RequestCustomerInfos(Uri uri)
{
    uri.MustBeHttpsUrl(url => new Exception("Why the heck is your URL \"{url}\" not using HTTPS? What kind of developer are you?");

    // Further code in your method...
}
```

You'll probably use the default assertions most often, but Light.GuardClauses allows you to customize everything to your needs if necessary.
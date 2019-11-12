# Identity Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → Identity

```cs
public class Identity
{

  // Properties
  public string Id { get; }

  // Methods
  public static Identity GetById(string id);
  public static Identity GetByName(string name);
  public static Identity GetByName(string name, ICachePublicAPI cache);
}
```

# Permissions Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → Permissions

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class Permissions
{

  // Properties
  public string AliasIdentitiesList { get; }
  public Permissions Current { get; }
  public string IdentitiesList { get; }

  // Methods
  public static string[] GetAncestorIdentityIds(IInnovatorDatabase innovatorDatabase, string[] identityIds);
  public static string[] GetDescendantIdentityIds(IInnovatorDatabase innovatorDatabase, string[] identityIds);
  public static string GetIdentitiesList(IInnovatorDatabase innovatorDatabase, string userId);
  public static bool GrantIdentity(Identity identity);
  public static bool RevokeIdentity(Identity identity);
}
```
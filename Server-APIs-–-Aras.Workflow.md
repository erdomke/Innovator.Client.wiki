# ActivityAssignment Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ActivityAssignment

```cs
public class ActivityAssignment
{

  // Properties
  public string Id { get; }
  public string Path { get; }
}
```

# IOnActivateServerMethod Interface

```cs
public interface IOnActivateServerMethod
{

  // Methods
  public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnActivateEventArgs eventData, XmlDocument outDom);
}
```

# IOnAssignServerMethod Interface

```cs
public interface IOnAssignServerMethod
{

  // Methods
  public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnAssignEventArgs eventData, XmlDocument outDom);
}
```

# IOnCloseServerMethod Interface

```cs
public interface IOnCloseServerMethod
{

  // Methods
  public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnCloseEventArgs eventData, XmlDocument outDom);
}
```

# IOnDelegateServerMethod Interface

```cs
public interface IOnDelegateServerMethod
{

  // Methods
  public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnDelegateEventArgs eventData, XmlDocument outDom);
}
```

# IOnDueServerMethod Interface

```cs
public interface IOnDueServerMethod
{

  // Methods
  public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnDueEventArgs eventData, XmlDocument outDom);
}
```

# IOnEscalateServerMethod Interface

```cs
public interface IOnEscalateServerMethod
{

  // Methods
  public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnEscalateEventArgs eventData, XmlDocument outDom);
}
```

# IOnRefuseServerMethod Interface

```cs
public interface IOnRefuseServerMethod
{

  // Methods
  public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnRefuseEventArgs eventData, XmlDocument outDom);
}
```

# IOnRemindServerMethod Interface

```cs
public interface IOnRemindServerMethod
{

  // Methods
  public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnRemindEventArgs eventData, XmlDocument outDom);
}
```

# IOnVoteServerMethod Interface

```cs
public interface IOnVoteServerMethod
{

  // Methods
  public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnVoteEventArgs eventData, XmlDocument outDom);
}
```

# OnActivateEventArgs Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → WorkflowEventArgs → OnActivateEventArgs

```cs
public class OnActivateEventArgs : Aras.Workflow.WorkflowEventArgs
{
}
```

# OnAssignEventArgs Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → WorkflowEventArgs → OnAssignEventArgs

```cs
public class OnAssignEventArgs : Aras.Workflow.WorkflowEventArgs
{
}
```

# OnCloseEventArgs Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → WorkflowEventArgs → OnCloseEventArgs

```cs
public class OnCloseEventArgs : Aras.Workflow.WorkflowEventArgs
{

  // Properties
  public ActivityAssignment CurrentAssignment { get; }
}
```

# OnDelegateEventArgs Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → WorkflowEventArgs → OnDelegateEventArgs

```cs
public class OnDelegateEventArgs : Aras.Workflow.WorkflowEventArgs
{

  // Properties
  public ActivityAssignment CurrentAssignment { get; }
  public ActivityAssignment NewAssignment { get; }
}
```

# OnDueEventArgs Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → WorkflowEventArgs → OnDueEventArgs

```cs
public class OnDueEventArgs : Aras.Workflow.WorkflowEventArgs
{

  // Properties
  public ActivityAssignment CurrentAssignment { get; }
}
```

# OnEscalateEventArgs Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → WorkflowEventArgs → OnDelegateEventArgs → OnEscalateEventArgs

```cs
public class OnEscalateEventArgs : Aras.Workflow.OnDelegateEventArgs
{
}
```

# OnRefuseEventArgs Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → WorkflowEventArgs → OnDelegateEventArgs → OnRefuseEventArgs

```cs
public class OnRefuseEventArgs : Aras.Workflow.OnDelegateEventArgs
{
}
```

# OnRemindEventArgs Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → WorkflowEventArgs → OnRemindEventArgs

```cs
public class OnRemindEventArgs : Aras.Workflow.WorkflowEventArgs
{

  // Properties
  public ActivityAssignment CurrentAssignment { get; }
}
```

# OnVoteEventArgs Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → WorkflowEventArgs → OnVoteEventArgs

```cs
public class OnVoteEventArgs : Aras.Workflow.WorkflowEventArgs
{

  // Properties
  public ActivityAssignment CurrentAssignment { get; }
  public IList<WorkflowProcessPath> VotePaths { get; }
}
```

# WorkflowEventArgs Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → WorkflowEventArgs

```cs
public class WorkflowEventArgs
{
}
```

# WorkflowProcessPath Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → WorkflowProcessPath

```cs
public class WorkflowProcessPath
{

  // Properties
  public string Name { get; }
}
```
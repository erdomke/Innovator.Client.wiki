# ActivityIsClonedAlreadyException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ActivityIsClonedAlreadyException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ActivityIsClonedAlreadyException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public ActivityIsClonedAlreadyException();
public ActivityIsClonedAlreadyException(string faultMessage);
public ActivityIsClonedAlreadyException(string message, Exception exception);
```

# AddItemProxy Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class AddItemProxy : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → AddItemProxy

## Methods

```cs
public void AddItem(ref XmlDocument itemDom, ref XmlDocument responseDom);
```

# AfterVersionEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class AfterVersionEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → AfterVersionEventArgs

## Properties

```cs
public string NewItemId { get; };
```

# AlreadyLoggedInException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class AlreadyLoggedInException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → AlreadyLoggedInException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public AlreadyLoggedInException();
public AlreadyLoggedInException(string message);
public AlreadyLoggedInException(string message, Exception exception);
```

# AmbiguousCriteriaException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class AmbiguousCriteriaException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → AmbiguousCriteriaException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public AmbiguousCriteriaException();
public AmbiguousCriteriaException(string faultMessage);
public AmbiguousCriteriaException(string message, Exception innerException);
```

# ApplyItemProxy Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ApplyItemProxy : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → ApplyItemProxy

## Properties

```cs
public InnovatorDatabase InnDatabase { get; };
```

## Methods

```cs
public void ApplyItem(ref XmlDocument inDom, ref XmlDocument outDom);
public void ApplyMethod(ref XmlDocument inDom, ref XmlDocument outDom);
public void ApplySQL(ref XmlDocument inDom, ref XmlDocument passedOutDom);
public void EditItem(XmlDocument itemDom, XmlDocument responseDom);
public bool ExecuteMethodByName(ref XmlDocument inDom, ref XmlDocument outDom, ref string methodName);
public bool ExecuteMethodByName(ref XmlDocument inDom, ref XmlDocument outDom, ref string methodName, ref bool mustBeCalled);
```

# AttributeIdIsMissingException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class AttributeIdIsMissingException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → AttributeIdIsMissingException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public AttributeIdIsMissingException();
public AttributeIdIsMissingException(string faultMessage);
public AttributeIdIsMissingException(string message, Exception innerException);
```

# AuthenticationBrokerValidationException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class AuthenticationBrokerValidationException : System.Exception
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → AuthenticationBrokerValidationException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public AuthenticationBrokerValidationException();
public AuthenticationBrokerValidationException(string message);
public AuthenticationBrokerValidationException(string message, Exception exception);
```

# BaseHttpHandler Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class BaseHttpHandler : System.Web.UI.Page
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Control](https://docs.microsoft.com/en-us/dotnet/api/system.web.ui.control) → [TemplateControl](https://docs.microsoft.com/en-us/dotnet/api/system.web.ui.templatecontrol) → [Page](https://docs.microsoft.com/en-us/dotnet/api/system.web.ui.page) → BaseHttpHandler

## Constructors

```cs
public BaseHttpHandler();
```

# CacheMethodInfo Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class CacheMethodInfo : Aras.IOME.ICacheable
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CacheMethodInfo

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

Implements ICacheable

## Methods

```cs
public string[] GetGuidsItemDependsOn();
```

# CacheSegmentType Enum

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public enum CacheSegmentType
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum) → CacheSegmentType

## Fields

```cs
{
  Metadata = 0,
  Application = 1,
}
```

# CallContext Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class CallContext : System.IDisposable
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CallContext

Implements [IDisposable](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable)

## Constructors

```cs
public CallContext(HttpApplication application);
public CallContext(HttpContext context);
```

## Properties

```cs
public AddItemProxy AddItem { get; };
public HttpApplicationState Application { get; };
public ApplyItemProxy ApplyItem { get; };
public ICachePublicAPI Cache { get; };
public HttpContext Context { get; };
public DB DB { get; };
public Email Email { get; };
public IEnvironmentAttributeModule EnvironmentAttributeModule { get; };
public ErrorLookup ErrorLookup { get; };
public ExportImport ExportImport { get; };
public GetItemProxy GetItem { get; };
public GetItemGrid GetItemGrid { get; };
public GuidModule Guid { get; };
public IIdentityModule Identity { get; };
public ItemMethods ItemMethods { get; };
public Lifecycle LifeCycle { get; };
public Permissions Permissions { get; };
public PropertyValidator PropertyValidator { get; };
public IQueueProcessingModule QueueProcessingModule { get; };
public HttpRequest Request { get; };
public IContextState RequestState { get; };
public HttpResponse Response { get; };
public HttpServerUtility Server { get; };
public ServerEnvironment ServerEnvironment { get; };
public HttpSessionStateBase Session { get; };
public IHttpSessionStateManager SessionStateManager { get; };
public Startup Startup { get; };
public SystemEventLogger SystemEventLogger { get; };
public Tasks Tasks { get; };
public ITokenProtectedFunctionsPublicAPI TokenProtectedFunctions { get; };
public Transaction Transaction { get; };
public Transformation Transformation { get; };
public UpdateItemProxy UpdateItem { get; };
public Utilities Utilities { get; };
public Variables Variables { get; };
public Workflow Workflow { get; };
public XmlProxy XML { get; };
```

## Methods

```cs
public void Dispose();
```

# CCProxy Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy

## Properties

```cs
public CallContext CCO { get; };
public InnovatorDatabase InnDatabase { get; };
```

## Methods

```cs
public void AddItem(ref XmlDocument itemDom, ref XmlDocument responseDom);
public void ApplyItem(ref XmlDocument itemDom, ref XmlDocument responseDom);
public void CreateNewRelationship(ref string itemTypeName, ref XmlElement sourceItem, ref string relatedItemId, ref XmlDocument responseDom);
public XmlDocument CreateXMLDocument();
public bool ExecuteMethodByName(ref XmlDocument inDom, ref XmlDocument outDom, ref string methodName, ref bool mustBeCalled);
public void GetItem(ref XmlDocument itemDom, ref XmlDocument responseDom);
public string GetItemProperty(XmlNode node, string elementXPath);
public string GetKeyedName(ref string itemTypeName, ref string id, ref bool useGeneralMethod);
public string GetLogsFolderPath();
public string GetUserID();
public void MakeResponseMessage(XmlDocument xmlDom, string msg);
public static bool RemoveItemProperty(ref XmlElement node, ref string element);
public void SaveTextData(string fileName, string text2Save, bool append2File);
public void SetItemProperty(ref XmlElement node, ref string element, ref string value);
```

# ClassificationCannotBeChangedException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ClassificationCannotBeChangedException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ClassificationCannotBeChangedException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public ClassificationCannotBeChangedException();
public ClassificationCannotBeChangedException(string message);
public ClassificationCannotBeChangedException(string message, Exception exception);
```

# ClientLogOnPolicy Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ClientLogOnPolicy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ClientLogOnPolicy

## Constructors

```cs
public ClientLogOnPolicy(string allowedDomainNamesPattern, string allowedDomainUsersPattern, string deniedDomainUsersPattern);
```

## Properties

```cs
public string AllowedDomainNamesPattern { get; };
public string AllowedDomainUsersPattern { get; };
public string DeniedDomainUsersPattern { get; };
```

# ClientMethodInfo Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ClientMethodInfo : Aras.IOME.ICacheable
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ClientMethodInfo

Implements ICacheable

## Properties

```cs
public string Id { get; };
public string MethodCode { get; };
public string MethodType { get; };
public string Name { get; };
```

## Methods

```cs
public string[] GetGuidsItemDependsOn();
```

# CopiedItemInfo Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class CopiedItemInfo : System.IEquatable<CopiedItemInfo>
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CopiedItemInfo

Implements [IEquatable\<CopiedItemInfo>](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1)

## Properties

```cs
public string ItemTypeName { get; };
public string NewId { get; };
```

## Methods

```cs
public bool Equals(CopiedItemInfo other);
```

# CryptographicException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class CryptographicException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → CryptographicException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public CryptographicException();
public CryptographicException(string faultMessage);
public CryptographicException(string message, Exception exception);
```

# CurrentStateIsNullException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class CurrentStateIsNullException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → CurrentStateIsNullException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public CurrentStateIsNullException();
public CurrentStateIsNullException(string faultMessage);
public CurrentStateIsNullException(string message, Exception exception);
```

# DB Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class DB : Aras.Server.Core.CCProxy, System.IDisposable
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → DB

Implements [IDisposable](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable)

## Properties

```cs
public Dictionary<InnovatorDatabase, Int32> ActiveDatabases { get; };
public string DatabaseConnectType { get; set; };
public string DatabaseName { get; };
public InnovatorDatabase InnDatabase { get; set; };
```

## Methods

```cs
public void CloseDBConnections();
public void CommitTransactions();
public void Dispose();
public string GenerateTableName(string itemTypeName);
public InnovatorDatabase GetDatabase();
public InnovatorDatabase GetDatabase(int flag);
public void GetNextSequence(ref XmlDocument itemDom, ref XmlDocument responseDom);
public string GetUserAliases(string userId);
public void GetUserWorkingDirectory(ref XmlDocument itemDom, ref XmlDocument responseDom);
public bool InitGlobalDBVariables(string dbName);
public void RollbackDBTransactions();
```

# DBPrimaryKeyConstraintViolationException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class DBPrimaryKeyConstraintViolationException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → DBPrimaryKeyConstraintViolationException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public DBPrimaryKeyConstraintViolationException();
public DBPrimaryKeyConstraintViolationException(string message);
public DBPrimaryKeyConstraintViolationException(string message, Exception exception);
```

# DBUniqueConstraintViolationException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class DBUniqueConstraintViolationException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → DBUniqueConstraintViolationException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public DBUniqueConstraintViolationException();
public DBUniqueConstraintViolationException(string message);
public DBUniqueConstraintViolationException(string message, Exception exception);
```

# DBUniqueIndexViolationException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class DBUniqueIndexViolationException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → DBUniqueIndexViolationException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public DBUniqueIndexViolationException();
public DBUniqueIndexViolationException(string message);
public DBUniqueIndexViolationException(string message, Exception exception);
```

# Email Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class Email : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → Email

## Methods

```cs
public void SendEmailEx(ref XmlElement item, ref XmlElement emailElem, string identityName, ref XmlDocument responseDom);
public void SendEmailExternal(ref XmlDocument itemDom, ref XmlDocument responseDom);
public void SendEmailToIdentity(ref string toIdentity, ref string subject, ref string body, ref string fromUser);
public void SendEmailToIdentityEx(ref string toIdentity, ref string subject, ref string plainBody, ref string htmlBody, ref string fromUser);
public void setup_smtpmail_server_and_send(MailMessage msg);
public void SetupSmtpMailServerAndSend(MailMessage msg);
```

# ErrorLookup Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ErrorLookup : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → ErrorLookup

## Methods

```cs
public string Lookup(string name);
public string Lookup(string name, string par1);
public string Lookup(string name, object[] parameters);
public string Lookup(string name, string par1, string par2);
public string Lookup(string name, object par1, string par2, string par3);
```

# ExportImport Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ExportImport : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → ExportImport

## Methods

```cs
public void AddFileToRename(string fileId, string newFileName, XmlDocument resultDom);
public void CopyItem(ref XmlDocument inDom, ref XmlDocument outDom);
public void CopyItem2(ref XmlDocument itemDom, ref XmlDocument responseDom);
public void CopyItem2Internal(XmlDocument itemDom, XmlDocument responseDom);
public void CopyItemEx(ref XmlDocument itemDom, ref XmlDocument passedResponseDom);
public void RenamePhysicalFiles(XmlDocument outDom);
public void RestoreRenamedFiles(XmlDocument outDom);
```

# FailedLoginEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class FailedLoginEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → FailedLoginEventArgs

## Properties

```cs
public string LoginName { get; };
```

# FeatureTreeInfo Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class FeatureTreeInfo
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → FeatureTreeInfo

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public FeatureTreeInfo();
```

## Fields

```cs
public Nullable<DateTime> modified_on;
```

# GetItemGrid Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class GetItemGrid : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → GetItemGrid

## Methods

```cs
public void PopulateRelationshipsTables(XmlDocument inDom, XmlDocument outDom);
```

# GetItemProxy Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class GetItemProxy : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → GetItemProxy

## Methods

```cs
public void ApplyItem(ref XmlDocument itemDom, ref XmlDocument responseDom);
public void GetItem(ref XmlDocument itemDom, ref XmlDocument passedResponseDom);
public void GetItemAllVersions(ref XmlDocument itemDom, ref XmlDocument responseDom);
public string GetItemByCriteria(XmlDocument itemDom, XmlDocument responseDom);
public bool GetItemByCriteriaEx(ref XmlDocument inDom, ref XmlDocument outDom, ref StringBuilder sql, ref string where, ref short counter, short parentNum, ref string result, string nodeName1, string nodeName2);
public XmlDocument GetItemById(string ctName, string id, int levels, string configPath, string selectAttr);
public XmlDocument GetItemByName(string ctName, string name, int levels, string configPath, string selectAttribute);
public void GetItemConfig(XmlDocument inDom, XmlDocument outDom);
public void GetItemLastVersion(ref XmlDocument itemDom, ref XmlDocument responseDom);
public void GetItemRelationships(ref XmlDocument inDom, ref XmlDocument outDom);
public void GetItemRepeatConfig(XmlDocument itemDom, XmlDocument responseDom);
public void GetRelatedItem(ref XmlDocument itemDom, ref XmlDocument responseDom);
public void GetSingleItem(string itemTypeName, string itemId, string selectProperties, XmlDocument outDom);
public string[] MakeFieldListArray(string selectList);
```

# GuidModule Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class GuidModule
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → GuidModule

## Methods

```cs
public static bool IsIdValid(string itemId, bool doThrowException);
```

# ICachePublicAPI Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface ICachePublicAPI
```

## Methods

```cs
public void add_cache_messages(ref XmlDocument responseDom);
public void AddCacheMessage(XmlDocument responseDom);
public void CacheDiag(XmlDocument inDom, XmlDocument outDom);
public void ClearAllServerCaches();
public void ClearCacheByID(string comment, string itemId);
public void ClearCachedItem(ref string itemTypeName, ref string itemId);
public void ClearCachedItemById(string itemTypeName, string id);
public void ClearCachedItemById(string itemTypeName, string id, string comment);
public void ClearPropertiesInCache(string sourceId);
public void ClearRelTypes(ref string id);
public void ClearServerCache(string ctName, ref string id);
public void ClearServerEventsCache(string sourceId, string eventName);
public void DatabaseCacheXml(XmlDocument outDom);
public XmlDocument GetCacheInfo(string varName);
public string GetDefaultWorkflowFromCache(string id);
public ArrayList GetEventFromCache_New(ref string id, ref string name);
public XmlElement getitem_cached(string ctName, string itemId);
public XmlElement GetItemCached(string ctName, string itemId);
public XmlElement GetItemTypeFromCache(ref string typeId, ref string accessType);
public ArrayList GetLanguagesFromCache();
public XmlElement GetLCSFromCache(string id);
public XmlElement GetListFromCache(string id, string accessType);
public XmlElement GetMethodFromCache(ref string methodId);
public ArrayList GetPropertiesFromCache(string sourceId);
public XmlElement GetPropertyByIdFromCache(string sourceId, string propId);
public XmlElement GetPropertyFromCache(string sourceId, string propName);
public IList GetRelListFromCache(ref string sourceId, bool includeForAlls);
public XmlElement GetRelTypeFromCache(ref string relationshipId, ref string accessType);
public IList GetUsedasRelFromCache(ref string relatedId);
public XmlElement GetVarFromCache(string name);
public int itemtype_cache_levels(string ctName);
public bool itemtype_is_cached(string ctName);
public bool itemtype_is_cached_m(string ctName, int maxLevel);
public void storeitem_cached(XmlElement result);
```

# IContextState Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IContextState
```

## Properties

```cs
public int Count { get; };
public object this[object key] { get; set; };
```

## Methods

```cs
public void Add(object key, object value);
public void Clear();
public bool Contains(object key);
public void Remove(object key);
```

# IdentityInfo Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class IdentityInfo
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → IdentityInfo

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Properties

```cs
public string Id { get; };
public string Name { get; };
```

# IExceptionDetail Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IExceptionDetail
```

## Properties

```cs
public string GetNameOfDetail { get; };
```

## Methods

```cs
public IXPathNavigable ToXmlElement(IXPathNavigable faultDom);
```

# IHttpSessionStateManager Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IHttpSessionStateManager
```

## Methods

```cs
public void AquireExclusiveLock();
```

# IIdentityModule Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IIdentityModule
```

## Methods

```cs
public string GetIdentityIdByName(string name);
public string GetIdentityIdByUserId(string userId);
public string GetIdentityNameByIdentityId(string identityId);
public string GetIdentityNameByUserId(string userId);
public string GetSystemIdentity(string systemIdentityName, XmlElement item);
public string GetUserAliases(string userId);
```

# IInnovatorDatabase Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IInnovatorDatabase
```

## Properties

```cs
public int CommandTimeout { get; set; };
public ConnectionState ConnectionState { get; };
public string DatabaseServerName { get; };
public string EngineEdition { get; };
public bool HasActiveTransaction { get; };
```

## Methods

```cs
public void AddColumnConstraints(string tableName, string columnName, string defaultConstr);
public void AddIndex(string tableName, string columnName);
public void BeginTransaction();
public void BeginTransaction(IsolationLevel level);
public void CloseConnection();
public void CommitTransaction();
public string ConvertDotNetDateToSqlDate(DateTime dt, InnovatorDBCommandParameterCollection dbCmdParams);
public ILocker CreateDatabaseLocker();
public void CreateSecuredFunction(string instanceName, string permissionClause, bool isPolymorphic);
public void CreateStubSecuredFunction(string instanceName, XmlElement item);
public void CreateTable(string tableName);
public void CreateTable(string tableName, bool isHeap);
public void DropColumn(string tableName, string columnName);
public void DropColumnConstraints(string tableName, string columnName);
public void DropSecuredFunction(string instanceName);
public void DropTable(string tableName);
public void DropView(string viewName);
public bool ExecuteDDL(string sql, ref string rollbackSql);
public InnovatorDataSet ExecuteSelectCommand(string cmdText, InnovatorDBCommandParameterCollection cmdParameterCollection);
public int ExecuteSQL(string sql);
public int ExecuteSQL(string cmdText, InnovatorDBCommandParameterCollection cmdParameterCollection);
public Collection<String> GetConstraintByTableAndColumn(string tableName, string columnName);
public string GetDBObjectOwnerPrefix();
public string GetExistentDefConstrName(string tableName, string columnName);
public string GetExistentFKName(string tableName, string columnName);
public string GetExistentIndexName(string tableName, string columnName);
public string GetExistentPKName(string tableName);
public string GetExistentUConstrName(string tableName);
public Collection<String> GetIndexesByTableAndColumn(string tableName, string columnName);
public string GetNewFKName();
public string GetNewIndexName();
public string GetNewPKName();
public string GetNewUConstrName();
public string GetNextSequenceValue(string criteriaColumn, string criteriaValue);
public string GetTableName(ItemTypeInfo itemType);
public string GetTableName(string name);
public string GetUniqueParameterName(string tableName, string propName, InnovatorDBCommandParameterCollection dbParameters);
public bool IsIdListStandard(ref string idsList, string dbCmdParameterName, ref string selectWithParameterName);
public void OpenConnection();
public string QuoteName(string name);
public void RebuildSqlModule(string moduleName, string scheme);
public void RemoveIndex(string tableName, string columnName);
public void RenameColumn(string tableName, string oldColumnName, string newColumnName);
public void RenameSecuredFunction(string oldInstanceName, string newInstanceName, string permissionClause);
public void RenameTable(string oldTableName, string newTableName);
public void RollbackAndClose();
public void RollbackTransaction();
public string sqlLength();
public string sqlNow();
public string sqlNull();
public string sqlSelectFromNothing();
public string sqlStringPlus();
public string sqlSubstring();
public bool TableColumnExists(string tableName, string columnName);
public bool TableColumnExists(string schemaName, string tableName, string columnName);
public bool TableExists(string tableName);
public bool TableExists(string schemaName, string tableName);
public bool ViewExists(string viewName);
```

# IInnovatorDatabaseCommonInteractions Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IInnovatorDatabaseCommonInteractions : System.IDisposable
```

Implements [IDisposable](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable)

## Properties

```cs
public ConnectionState ConnectionState { get; };
public SqlConnection CurrentConnection { get; };
public SqlTransaction CurrentTransaction { get; };
public bool HasActiveTransaction { get; };
```

## Methods

```cs
public void BeginTransaction();
public void BeginTransaction(IsolationLevel isolationLevel);
public void CloseConnection();
public void CommitTransaction();
public void OpenConnection();
public void RollbackAndClose();
public void RollbackTransaction();
```

# IInnovatorServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IInnovatorServerMethod
```

## Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, XmlDocument outDom);
```

# ILocker Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface ILocker
```

## Methods

```cs
public void ReleaseLock(object lockObject);
public object TryGetLock(string key, ref bool lockTaken);
```

# IncompatiblePasswordHashAlgorithmException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class IncompatiblePasswordHashAlgorithmException : Aras.Server.Core.InnovatorServerAuthenticationException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → InnovatorServerAuthenticationException → IncompatiblePasswordHashAlgorithmException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public IncompatiblePasswordHashAlgorithmException();
public IncompatiblePasswordHashAlgorithmException(string message);
public IncompatiblePasswordHashAlgorithmException(string message, Exception exception);
```

## Methods

```cs
public void ToSoapFault(XmlDocument faultDom);
```

# IncorrectFileIdException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class IncorrectFileIdException : Aras.Server.Core.AuthenticationBrokerValidationException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → AuthenticationBrokerValidationException → IncorrectFileIdException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public IncorrectFileIdException();
public IncorrectFileIdException(string message);
public IncorrectFileIdException(string message, Exception exception);
```

## Properties

```cs
public string Message { get; };
```

# InnovatorApplication Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public abstract class InnovatorApplication
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → InnovatorApplication

## Methods

```cs
public static XmlDocument ServerInfoXmlDom(CallContext callContext);
```

# InnovatorDatabase Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public abstract class InnovatorDatabase : System.IDisposable, Aras.Server.Core.IInnovatorDatabase
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → InnovatorDatabase

Implements [IDisposable](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable), IInnovatorDatabase

## Properties

```cs
public int CommandTimeout { get; set; };
public ConnectionState ConnectionState { get; };
public string DatabaseServerName { get; };
public string EngineEdition { get; };
public bool HasActiveTransaction { get; };
```

## Methods

```cs
public abstract void AddColumn(string tableName, string columnName, string columnDefinition);
public abstract void AddColumnConstraints(string tableName, string columnName, string defaultConstr);
public abstract void AddIndex(string tableName, string columnName);
public void BeginTransaction();
public void BeginTransaction(IsolationLevel level);
public abstract InnovatorDataSet CallSelect(string procName, ref Hashtable args);
public abstract object CallSelectScalar(string procName, ref Hashtable args);
public void CloseConnection();
public void CommitTransaction();
public abstract string ConvertDotNetDateToSqlDate(DateTime dt, InnovatorDBCommandParameterCollection dbCmdParams);
public abstract ILocker CreateDatabaseLocker();
public abstract void CreateSecuredFunction(string instanceName, string permissionClause, bool isPolymorphic);
public abstract void CreateStubSecuredFunction(string instanceName, XmlElement item);
public abstract void CreateTable(string tableName);
public abstract void CreateTable(string tableName, bool isHeap);
public void Dispose();
public abstract void DropColumn(string tableName, string columnName);
public abstract void DropColumnConstraints(string tableName, string columnName);
public abstract void DropSecuredFunction(string instanceName);
public abstract void DropTable(string tableName);
public abstract void DropView(string viewName);
public abstract bool ExecuteDDL(string sql, ref string rollbackSql);
public InnovatorDataSet ExecutePageSelect(string sql, int curPage, int pageSize, string orderBy, ref int itemCount, int maxRecords);
public abstract InnovatorDataSet ExecuteSelect(string selectQuery);
public InnovatorDataSet ExecuteSelectCommand(string cmdText);
public InnovatorDataSet ExecuteSelectCommand(string cmdText, InnovatorDBCommandParameterCollection cmdParameterCollection);
public int ExecuteSQL(string sql);
public int ExecuteSQL(string cmdText, InnovatorDBCommandParameterCollection cmdParameterCollection);
public abstract Collection<String> GetConstraintByTableAndColumn(string tableName, string columnName);
public string GetDBObjectOwnerPrefix();
public abstract string GetExistentDefConstrName(string tableName, string columnName);
public abstract string GetExistentFKName(string tableName, string columnName);
public abstract string GetExistentIndexName(string tableName, string columnName);
public abstract string GetExistentPKName(string tableName);
public abstract string GetExistentUConstrName(string tableName);
public abstract Collection<String> GetIndexesByTableAndColumn(string tableName, string columnName);
public abstract string GetNewFKName();
public abstract string GetNewIndexName();
public abstract string GetNewPKName();
public abstract string GetNewUConstrName();
public abstract string GetNextSequenceValue(string criteriaColumn, string criteriaValue);
public abstract string GetTableName(ItemTypeInfo itemType);
public string GetTableName(string name);
public string GetUniqueParameterName(string tableName, string propName, InnovatorDBCommandParameterCollection dbParameters);
public abstract void InsertOneRow(string tableName, ref Hashtable hTable);
public bool IsIdListStandard(ref string idsList, string dbCmdParameterName, ref string selectWithParameterName);
public void OpenConnection();
public abstract string[] ParseDBError(string errorDescription);
public abstract string QuoteName(string name);
public abstract string QuoteValue(string value);
public abstract void RebuildSqlModule(string moduleName, string scheme);
public abstract void RemoveIndex(string tableName, string columnName);
public abstract void RenameColumn(string tableName, string oldColumnName, string newColumnName);
public abstract void RenameSecuredFunction(string oldInstanceName, string newInstanceName, string permissionClause);
public abstract void RenameTable(string oldTableName, string newTableName);
public void RollbackAndClose();
public void RollbackTransaction();
public abstract bool SecuredFunctionExists(string functionName);
public abstract string sqlCast(string data, string innovatorType);
public abstract string sqlLength();
public abstract string sqlNewId();
public abstract string sqlNow();
public abstract string sqlNull();
public abstract string sqlSelectFromNothing();
public abstract string sqlStringPlus();
public abstract string sqlSubstring();
public abstract bool TableColumnExists(string tableName, string columnName);
public abstract bool TableColumnExists(string schemaName, string tableName, string columnName);
public abstract bool TableExists(string tableName);
public abstract bool TableExists(string schemaName, string tableName);
public abstract void UpdateOneRow(string tableName, string whereCond, ref Hashtable hTable);
public abstract bool ViewExists(string viewName);
```

# InnovatorDatabaseException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class InnovatorDatabaseException : System.Exception
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorDatabaseException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public InnovatorDatabaseException();
public InnovatorDatabaseException(string msg);
public InnovatorDatabaseException(string msg, Exception innerException);
```

# InnovatorDatabaseInteractor Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public abstract class InnovatorDatabaseInteractor : Aras.Server.Core.IInnovatorDatabaseCommonInteractions
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → InnovatorDatabaseInteractor

Implements IInnovatorDatabaseCommonInteractions

## Properties

```cs
public ConnectionState ConnectionState { get; };
public string ConnectionString { get; };
public SqlConnection CurrentConnection { get; };
public SqlTransaction CurrentTransaction { get; };
public IsolationLevel DbIsolationLevel { get; };
public bool HasActiveTransaction { get; };
public bool IsDebugMode { get; };
```

## Methods

```cs
public void BeginTransaction();
public abstract void BeginTransaction(IsolationLevel isolationLevel);
public abstract void CloseConnection();
public abstract void CommitTransaction();
public void Dispose();
public abstract void OpenConnection();
public abstract void RollbackAndClose();
public abstract void RollbackTransaction();
```

# InnovatorDataSet Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class InnovatorDataSet : System.IDisposable
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → InnovatorDataSet

Implements [IDisposable](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable)

## Constructors

```cs
public InnovatorDataSet(DataSet dataSet);
```

## Properties

```cs
public bool Eof { get; };
public int FieldCount { get; };
public Array Fields { get; };
public bool HasRows { get; };
public object this[int index] { get; set; };
public object this[string index] { get; set; };
public object this[int index, object ifNullValue] { get; };
public object this[string index, object ifNullValue] { get; };
public int RowsNumber { get; };
```

## Methods

```cs
public void Close();
public void Dispose();
public string GetName(int ordinal);
public int GetOrdinal(string name);
public bool IsNull(string columnName);
public bool IsNull(int index);
public void MoveFirst();
public void MoveNext();
public void NextRecordset();
public object Value(int index);
public object Value(string index);
public object Value(int index, object ifNullValue);
public object Value(string index, object ifNullValue);
public void WriteXml(Stream stream);
```

# InnovatorDBCommandParameterCollection Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class InnovatorDBCommandParameterCollection
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → InnovatorDBCommandParameterCollection

# InnovatorException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class InnovatorException : System.Exception
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorException

Attributes [ObsoleteAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.obsoleteattribute), [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public InnovatorException();
```

## Fields

```cs
public string detail;
public string faultactor;
public string faultcode;
public string faultstring;
public string serverMessageXml;
```

# InnovatorGlobal Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class InnovatorGlobal : System.Web.HttpApplication
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [HttpApplication](https://docs.microsoft.com/en-us/dotnet/api/system.web.httpapplication) → InnovatorGlobal

## Constructors

```cs
public InnovatorGlobal();
```

# InnovatorServerAuthenticationException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class InnovatorServerAuthenticationException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → InnovatorServerAuthenticationException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public InnovatorServerAuthenticationException();
public InnovatorServerAuthenticationException(string message);
public InnovatorServerAuthenticationException(string message, Exception innerException);
```

## Methods

```cs
public void GetObjectData(SerializationInfo info, StreamingContext context);
public void ToSoapFault(XmlDocument faultDom);
```

# InnovatorServerConfig Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class InnovatorServerConfig : Aras.Web.Configuration.ServerConfig
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ServerConfig → InnovatorServerConfig

## Properties

```cs
public ClientLogOnPolicy ClientLogOnPolicy { get; };
```

## Methods

```cs
public string GetDBListAsXml();
public object GetOperatingParameter(string parameterName, object defaultValue);
public static InnovatorServerConfig GetServerConfig();
public XmlDocument GetXmlConfig();
```

# InnovatorServerException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class InnovatorServerException : System.Exception
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public InnovatorServerException();
public InnovatorServerException(XmlNode faultDom);
public InnovatorServerException(string message);
public InnovatorServerException(string message, Exception innerException);
```

## Methods

```cs
public void GetObjectData(SerializationInfo info, StreamingContext context);
public void ToSoapFault(XmlDocument faultDom);
```

# InnovatorSQLServerDatabase Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class InnovatorSQLServerDatabase : Aras.Server.Core.InnovatorDatabase
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → InnovatorDatabase → InnovatorSQLServerDatabase

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute), [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

## Constructors

```cs
public InnovatorSQLServerDatabase(XmlElement dbConnectionNode);
```

## Properties

```cs
public string DatabaseServerName { get; };
public string EngineEdition { get; };
```

## Methods

```cs
public void AddColumn(string tableName, string columnName, string columnDefinition);
public void AddColumnConstraints(string tableName, string columnName, string defaultConstr);
public void AddIndex(string tableName, string columnName);
public InnovatorDataSet CallSelect(string procName, ref Hashtable args);
public object CallSelectScalar(string procName, ref Hashtable args);
public string ConvertDotNetDateToSqlDate(DateTime dt, InnovatorDBCommandParameterCollection dbCmdParams);
public ILocker CreateDatabaseLocker();
public void CreateSecuredFunction(string instanceName, string permissionClause, bool isPolymorphic);
public void CreateStubSecuredFunction(string instanceName, XmlElement item);
public void CreateTable(string tableName);
public void CreateTable(string tableName, bool isHeap);
public void DropColumn(string tableName, string columnName);
public void DropColumnConstraints(string tableName, string columnName);
public void DropSecuredFunction(string instanceName);
public void DropTable(string tableName);
public void DropView(string viewName);
public bool ExecuteDDL(string sql, ref string rollbackSql);
public InnovatorDataSet ExecuteSelect(string selectQuery);
public Collection<String> GetConstraintByTableAndColumn(string tableName, string columnName);
public string GetDBObjectOwnerPrefix();
public string GetExistentDefConstrName(string tableName, string columnName);
public string GetExistentFKName(string tableName, string columnName);
public string GetExistentIndexName(string tableName, string columnName);
public string GetExistentPKName(string tableName);
public string GetExistentUConstrName(string tableName);
public Collection<String> GetIndexesByTableAndColumn(string tableName, string columnName);
public string GetNewFKName();
public string GetNewIndexName();
public string GetNewPKName();
public string GetNewUConstrName();
public string GetNextSequenceValue(string criteriaColumn, string criteriaValue);
public string GetTableName(ItemTypeInfo itemType);
public void InsertOneRow(string tableName, ref Hashtable passedHashtable);
public string[] ParseDBError(string errorDescription);
public string QuoteName(string name);
public string QuoteValue(string value);
public void RebuildSqlModule(string moduleName, string scheme);
public void RemoveIndex(string tableName, string columnName);
public void RenameColumn(string tableName, string oldColumnName, string newColumnName);
public void RenameSecuredFunction(string oldInstanceName, string newInstanceName, string permissionClause);
public void RenameTable(string oldTableName, string newTableName);
public bool SecuredFunctionExists(string functionName);
public string sqlCast(string data, string innovatorType);
public string sqlLength();
public string sqlNewId();
public string sqlNow();
public string sqlNull();
public string sqlSelectFromNothing();
public string sqlStringPlus();
public string sqlSubstring();
public bool TableColumnExists(string tableName, string columnName);
public bool TableColumnExists(string schemaName, string tableName, string columnName);
public bool TableExists(string tableName);
public bool TableExists(string schemaName, string tableName);
public void UpdateOneRow(string tableName, string whereCond, ref Hashtable passedHashtable);
public bool ViewExists(string viewName);
```

# InnovatorSQLServerDatabaseInteractor Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class InnovatorSQLServerDatabaseInteractor : Aras.Server.Core.InnovatorDatabaseInteractor
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → InnovatorDatabaseInteractor → InnovatorSQLServerDatabaseInteractor

## Constructors

```cs
public InnovatorSQLServerDatabaseInteractor(string connectionString, IsolationLevel isolationLevel);
public InnovatorSQLServerDatabaseInteractor(string connectionString, IsolationLevel isolationLevel, bool isDebugMode);
```

## Properties

```cs
public ConnectionState ConnectionState { get; };
public bool HasActiveTransaction { get; };
```

## Methods

```cs
public void BeginTransaction(IsolationLevel isolationLevel);
public void CloseConnection();
public void CommitTransaction();
public void OpenConnection();
public void RollbackAndClose();
public void RollbackTransaction();
```

# InsufficientPermissionsException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class InsufficientPermissionsException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → InsufficientPermissionsException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public InsufficientPermissionsException();
public InsufficientPermissionsException(string message);
public InsufficientPermissionsException(string message, Exception innerException);
```

# InvalidEffectiveDateValueException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class InvalidEffectiveDateValueException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → InvalidEffectiveDateValueException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public InvalidEffectiveDateValueException();
public InvalidEffectiveDateValueException(string message);
public InvalidEffectiveDateValueException(string message, Exception innerException);
```

# InvalidIsolationLevelException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class InvalidIsolationLevelException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → InvalidIsolationLevelException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public InvalidIsolationLevelException();
public InvalidIsolationLevelException(string faultMessage);
public InvalidIsolationLevelException(string message, Exception innerException);
```

# InvalidSuperUserIdException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class InvalidSuperUserIdException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → InvalidSuperUserIdException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public InvalidSuperUserIdException();
public InvalidSuperUserIdException(string faultMessage);
public InvalidSuperUserIdException(string message, Exception innerException);
```

# InvalidWhereClauseException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class InvalidWhereClauseException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → InvalidWhereClauseException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public InvalidWhereClauseException();
public InvalidWhereClauseException(string message);
public InvalidWhereClauseException(string faultMessage, Exception innerException);
```

# IOMConnection Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class IOMConnection : Aras.IOM.ServerConnectionBase
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ServerConnectionBase → IOMConnection

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

## Fields

```cs
public CallContext CCO;
```

## Methods

```cs
public void CallAction(string actionName, XmlDocument inDom, XmlDocument outDom);
public void DebugLog(string reason, object msg);
public bool DebugLogP();
public string GetDatabaseName();
public string[] GetDatabases();
public string getFileUrl(string fileId, UrlType type);
public ArrayList getFileUrls(ArrayList fileIds, UrlType type);
public string GetLicenseInfo(string issuer, string addonName);
public object GetOperatingParameter(string name, object defaultvalue);
public object GetSrvContext();
public string getUserID();
public string GetValidateUserXmlResult();
```

# IOnAddServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnAddServerMethod
```

## Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnAddEventArgs eventData, XmlDocument outDom);
```

# IOnAfterAddServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnAfterAddServerMethod
```

## Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnAfterAddEventArgs eventData, XmlDocument outDom);
```

# IOnAfterCopyServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnAfterCopyServerMethod
```

## Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnAfterCopyEventArgs eventData, XmlDocument outDom);
```

# IOnAfterDeleteServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnAfterDeleteServerMethod
```

## Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnAfterDeleteEventArgs eventData, XmlDocument outDom);
```

# IOnAfterPromoteServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnAfterPromoteServerMethod
```

## Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnAfterPromoteEventArgs eventData, XmlDocument outDom);
```

# IOnAfterResetLifecycleServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnAfterResetLifecycleServerMethod
```

## Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnAfterResetLifecycleEventArgs eventData, XmlDocument outDom);
```

# IOnAfterSyncAddServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnAfterSyncAddServerMethod
```

## Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnAfterSyncAddEventArgs eventData, XmlDocument outDom);
```

# IOnAfterSyncUpdateServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnAfterSyncUpdateServerMethod
```

## Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnAfterSyncUpdateEventArgs eventData, XmlDocument outDom);
```

# IOnAfterUpdateServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnAfterUpdateServerMethod
```

## Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnAfterUpdateEventArgs eventData, XmlDocument outDom);
```

# IOnAfterVersionServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnAfterVersionServerMethod
```

## Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, AfterVersionEventArgs eventData, XmlDocument outDom);
```

# IOnBeforeDeleteServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnBeforeDeleteServerMethod
```

## Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnBeforeDeleteEventArgs eventData, XmlDocument outDom);
```

# IOnBeforePromoteServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnBeforePromoteServerMethod
```

## Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnBeforePromoteEventArgs eventData, XmlDocument outDom);
```

# IOnBeforeSyncUpdateServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnBeforeSyncUpdateServerMethod
```

## Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnBeforeSyncUpdateEventArgs eventData, XmlDocument outDom);
```

# IOnBeforeUpdateServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnBeforeUpdateServerMethod
```

## Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnBeforeUpdateEventArgs eventData, XmlDocument outDom);
```

# IOnDeleteServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnDeleteServerMethod
```

## Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnDeleteEventArgs eventData, XmlDocument outDom);
```

# IOnFailedLoginInnovatorServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnFailedLoginInnovatorServerMethod
```

## Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, FailedLoginEventArgs eventData, XmlDocument outDom);
```

# IOnGetServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnGetServerMethod
```

## Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnGetEventArgs eventData, XmlDocument outDom);
```

# IOnLogoutInnovatorServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnLogoutInnovatorServerMethod
```

## Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, LogoutEventArgs eventData, XmlDocument outDom);
```

# IOnPromoteServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnPromoteServerMethod
```

## Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnPromoteEventArgs eventData, XmlDocument outDom);
```

# IOnSuccessfulLoginInnovatorServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnSuccessfulLoginInnovatorServerMethod
```

## Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, SuccessfulLoginEventArgs eventData, XmlDocument outDom);
```

# IOnUpdateServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnUpdateServerMethod
```

## Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnUpdateEventArgs eventData, XmlDocument outDom);
```

# IQueueProcessingModule Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IQueueProcessingModule
```

## Methods

```cs
public QueueProcessingCycle GetQueueProcessingCycle(XmlDocument inDom);
```

# ItemAnalysisException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ItemAnalysisException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ItemAnalysisException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public ItemAnalysisException();
public ItemAnalysisException(string faultMessage);
public ItemAnalysisException(string faultMessage, Exception innerException);
```

# ItemCannotBeLockedException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ItemCannotBeLockedException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ItemCannotBeLockedException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public ItemCannotBeLockedException();
public ItemCannotBeLockedException(string message);
public ItemCannotBeLockedException(string message, Exception innerException);
```

# ItemErrorException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ItemErrorException : System.Exception
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → ItemErrorException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public ItemErrorException();
public ItemErrorException(Item error);
public ItemErrorException(string message);
public ItemErrorException(string message, Exception ex);
```

## Properties

```cs
public Item Error { get; };
```

## Methods

```cs
public void GetObjectData(SerializationInfo info, StreamingContext context);
```

# ItemIsAlreadyLockedException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ItemIsAlreadyLockedException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ItemIsAlreadyLockedException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public ItemIsAlreadyLockedException();
public ItemIsAlreadyLockedException(string message);
public ItemIsAlreadyLockedException(string message, Exception innerException);
```

# ItemIsLockedBySomeoneElseException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ItemIsLockedBySomeoneElseException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ItemIsLockedBySomeoneElseException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public ItemIsLockedBySomeoneElseException();
public ItemIsLockedBySomeoneElseException(string message);
public ItemIsLockedBySomeoneElseException(string message, Exception innerException);
```

# ItemIsLockedException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ItemIsLockedException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ItemIsLockedException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public ItemIsLockedException();
public ItemIsLockedException(string message);
public ItemIsLockedException(string message, Exception innerException);
```

# ItemIsNotLockedException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ItemIsNotLockedException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ItemIsNotLockedException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public ItemIsNotLockedException();
public ItemIsNotLockedException(string message);
public ItemIsNotLockedException(string message, Exception innerException);
```

# ItemMethods Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ItemMethods : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → ItemMethods

## Methods

```cs
public void AddRelationship(ref XmlDocument relationshipDom, ref XmlDocument responseDom);
public void GetAffectedItems(XmlDocument inDom, XmlDocument outDom);
public bool isLocked(ref string itemTypeId, ref string itemId, ref XmlDocument outDom);
public void LockItem(XmlDocument itemDom, XmlDocument responseDom);
public void PurgeItem(XmlDocument inDom, XmlDocument outDom);
public void UnlockItem(XmlDocument itemDom, XmlDocument responseDom);
```

# ItemNotAllowedForVersionException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ItemNotAllowedForVersionException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ItemNotAllowedForVersionException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public ItemNotAllowedForVersionException();
public ItemNotAllowedForVersionException(string faultMessage);
public ItemNotAllowedForVersionException(string message, Exception innerException);
```

# ItemNotFoundException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ItemNotFoundException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ItemNotFoundException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public ItemNotFoundException();
public ItemNotFoundException(string message);
public ItemNotFoundException(string message, Exception innerException);
```

# ItemTypeInfo Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ItemTypeInfo : Aras.IOME.ICacheable
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ItemTypeInfo

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

Implements ICacheable

## Methods

```cs
public string[] GetGuidsItemDependsOn();
```

# ItemTypeNotFoundException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ItemTypeNotFoundException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ItemTypeNotFoundException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public ItemTypeNotFoundException();
public ItemTypeNotFoundException(string message);
public ItemTypeNotFoundException(string message, Exception innerException);
```

# ItemTypeNotVersionableException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ItemTypeNotVersionableException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ItemTypeNotVersionableException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public ItemTypeNotVersionableException();
public ItemTypeNotVersionableException(string faultMessage);
public ItemTypeNotVersionableException(string message, Exception innerException);
```

# ITokenProtectedFunctionsPublicAPI Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface ITokenProtectedFunctionsPublicAPI
```

## Properties

```cs
public string FunctionProtectionToken { get; };
```

# Lifecycle Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class Lifecycle : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → Lifecycle

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

## Methods

```cs
public void GetItemNextStates(XmlDocument inDom, XmlDocument outDom);
public void PromoteItem(XmlDocument inDom, XmlDocument outDom);
public void ResetLifecycle(ref XmlDocument inDom, ref XmlDocument outDom);
public void SetDefaultLifecycle(ref XmlDocument inDom, ref XmlDocument outDom);
```

# LifeCycleMapInfo Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class LifeCycleMapInfo : Aras.IOME.ICacheable
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → LifeCycleMapInfo

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute), [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

Implements ICacheable

## Properties

```cs
public string Id { get; };
public string Name { get; };
public LifeCycleStateInfo StartState { get; };
```

## Methods

```cs
public string[] GetGuidsItemDependsOn();
```

# LifeCycleStateInfo Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class LifeCycleStateInfo : Aras.IOME.ICacheable
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → LifeCycleStateInfo

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute), [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

Implements ICacheable

## Properties

```cs
public string Id { get; };
public string Name { get; };
```

## Methods

```cs
public string[] GetGuidsItemDependsOn();
```

# LifeCycleTransitionInfo Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class LifeCycleTransitionInfo
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → LifeCycleTransitionInfo

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

## Properties

```cs
public LifeCycleStateInfo FromState { get; };
public string Id { get; };
public LifeCycleMapInfo LifeCycleMap { get; };
public IdentityInfo Role { get; };
public LifeCycleStateInfo ToState { get; };
```

# ListInfo Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ListInfo : Aras.IOME.ICacheable
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ListInfo

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

Implements ICacheable

## Methods

```cs
public string[] GetGuidsItemDependsOn();
```

# LogoutEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class LogoutEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → LogoutEventArgs

## Properties

```cs
public string LoginName { get; };
```

# MacPolicyException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class MacPolicyException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → MacPolicyException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public MacPolicyException();
public MacPolicyException(string faultMessage);
public MacPolicyException(string message, Exception innerException);
```

# MissingCriteriaException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class MissingCriteriaException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → MissingCriteriaException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public MissingCriteriaException();
public MissingCriteriaException(string faultMessage);
public MissingCriteriaException(string message, Exception innerException);
```

# ModuleParseToDate Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public abstract class ModuleParseToDate
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ModuleParseToDate

## Methods

```cs
public static string parseFromDate(DateTime dateTime, string datePattern);
public static string parseFromDate(DateTime dateTime, string datePattern, IFormatProvider formatProvider);
public static DateTime parseToDate(string dateString, string datePattern);
```

# NeitherTypeNorTypeIdIsSpecifiedException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class NeitherTypeNorTypeIdIsSpecifiedException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → NeitherTypeNorTypeIdIsSpecifiedException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public NeitherTypeNorTypeIdIsSpecifiedException();
public NeitherTypeNorTypeIdIsSpecifiedException(string message);
public NeitherTypeNorTypeIdIsSpecifiedException(string message, Exception innerException);
```

# OnAddEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class OnAddEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnAddEventArgs

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

## Methods

```cs
public void BaseAddItem();
public void BaseAddItem(bool ignorePermissions);
```

# OnAfterAddEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class OnAfterAddEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnAfterAddEventArgs

## Properties

```cs
public string Id { get; };
public IEnumerable<String> IdList { get; };
public string TypeId { get; };
```

# OnAfterCopyEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class OnAfterCopyEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnAfterCopyEventArgs

## Properties

```cs
public Dictionary<String, CopiedItemInfo> CopyResults { get; };
```

# OnAfterDeleteEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class OnAfterDeleteEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnAfterDeleteEventArgs

## Properties

```cs
public string Id { get; };
public IEnumerable<String> IdList { get; };
```

# OnAfterPromoteEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class OnAfterPromoteEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnAfterPromoteEventArgs

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

## Properties

```cs
public IDictionary<String, LifeCycleTransitionInfo> ItemTransitions { get; };
```

# OnAfterResetLifecycleEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class OnAfterResetLifecycleEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnAfterResetLifecycleEventArgs

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

## Properties

```cs
public IDictionary<String, ResetDefaultLifecycleInfo> ItemResetInfoDict { get; };
public LifecycleResetType LifecycleResetType { get; };
```

# OnAfterSyncAddEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class OnAfterSyncAddEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnAfterSyncAddEventArgs

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

## Properties

```cs
public string Id { get; };
public IEnumerable<String> IdList { get; };
public string TypeId { get; };
```

# OnAfterSyncUpdateEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class OnAfterSyncUpdateEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnAfterSyncUpdateEventArgs

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

## Properties

```cs
public string Id { get; };
public IEnumerable<String> IdList { get; };
public string TypeId { get; };
```

# OnAfterUpdateEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class OnAfterUpdateEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnAfterUpdateEventArgs

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

## Properties

```cs
public string Id { get; };
```

# OnBeforeDeleteEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class OnBeforeDeleteEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnBeforeDeleteEventArgs

## Properties

```cs
public string Id { get; };
public IEnumerable<String> IdList { get; };
```

# OnBeforePromoteEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class OnBeforePromoteEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnBeforePromoteEventArgs

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

## Properties

```cs
public IDictionary<String, LifeCycleTransitionInfo> ItemTransitions { get; };
```

# OnBeforeSyncUpdateEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class OnBeforeSyncUpdateEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnBeforeSyncUpdateEventArgs

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

## Properties

```cs
public string Id { get; };
public IEnumerable<String> IdList { get; };
public string TypeId { get; };
```

# OnBeforeUpdateEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class OnBeforeUpdateEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnBeforeUpdateEventArgs

## Properties

```cs
public string Id { get; };
public IEnumerable<String> IdList { get; };
```

# OnDeleteEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class OnDeleteEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnDeleteEventArgs

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

## Methods

```cs
public void BaseDeleteItem(XmlDocument outDom);
public void BaseDeleteItem(XmlDocument outDom, bool forceIgnorePermissions);
```

# OnGetEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class OnGetEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnGetEventArgs

## Properties

```cs
public bool ForceIgnorePermissions { get; };
public bool TemporaryFlagForIR058161PreventsExceptionThrownFromGetItem { get; set; };
```

## Methods

```cs
public void BaseGetItem(XmlDocument outDom);
public void BaseGetItem(XmlDocument outDom, bool forceIgnorePermissions);
```

# OnPromoteEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class OnPromoteEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnPromoteEventArgs

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

## Properties

```cs
public string ToStateName { get; };
```

## Methods

```cs
public void BasePromoteItem();
```

# OnUpdateEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class OnUpdateEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnUpdateEventArgs

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

## Methods

```cs
public void BaseUpdateItem(XmlDocument responseDom);
public void BaseUpdateItem(XmlDocument responseDom, bool forceIgnorePermissions);
```

# PasswordExpiredException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class PasswordExpiredException : Aras.Server.Core.InnovatorServerAuthenticationException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → InnovatorServerAuthenticationException → PasswordExpiredException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public PasswordExpiredException();
public PasswordExpiredException(string message);
public PasswordExpiredException(string message, Exception innerException);
```

## Methods

```cs
public void GetObjectData(SerializationInfo info, StreamingContext context);
public void ToSoapFault(XmlDocument faultDom);
```

# PatternMismatchException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class PatternMismatchException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → PatternMismatchException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public PatternMismatchException();
public PatternMismatchException(string message);
public PatternMismatchException(string message, Exception innerException);
```

# Permissions Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class Permissions : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → Permissions

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

## Methods

```cs
public void debuglog_user_info();
public void DebugLogUserInfo();
public void error_if_not_superuser(string operation);
public void ErrorIfNotSuperUser(string operation);
public string GetIdentityIDbyName(string name);
public string GetIdentityIDbyNameFromDB(string name);
public static void GetIdentityList(XmlDocument itemDom, XmlDocument responseDom);
public string[] GetLoginInfoByUserLoginName(string loginName);
public XmlElement GetPermission(XmlElement item);
public bool GetPermissions(string itemId, string itemTypeId, string permissionType, XmlDocument outDom);
public bool GetPermissionsEx(XmlElement itemType, string itemId, string identityList, string permissionType);
public bool IdentityListHasId(string identityList, string id1);
public bool IdentityListHasId(string identityList, string id1, string id2);
public void RemoveItemAccesses(ref string itemId, ref string itemTypeName);
public void RemovePrivatePermission(ref string permissionId, ref XmlDocument responseDom);
public void ResetAllItemsAccess(ref XmlDocument itemDom, ref XmlDocument responseDom);
public void ResetAllItemsAccessInternal(XmlDocument itemDom, XmlDocument responseDom);
public void ResetItemAccess(ref XmlDocument itemDom, ref XmlDocument responseDom);
public void ResetItemAccessInternal(XmlDocument itemDom, XmlDocument responseDom);
public bool set_error_if_not_superuser(XmlDocument outdom, string operation, bool adminOk);
public void SetNamedPermission(ref XmlElement item, string permissionName);
public bool UserHasAdminIdentity();
public bool UserHasRootIdentity();
public bool UserHasRootOrAdminIdentity();
public void ValidateUser(XmlDocument validateDom, XmlDocument responseDom);
```

# PermissionsException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class PermissionsException : Aras.Server.Core.AuthenticationBrokerValidationException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → AuthenticationBrokerValidationException → PermissionsException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public PermissionsException();
public PermissionsException(string message);
public PermissionsException(string message, Exception exception);
```

## Properties

```cs
public string Message { get; };
```

# PermissionsNoCanAddFoundException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class PermissionsNoCanAddFoundException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → PermissionsNoCanAddFoundException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public PermissionsNoCanAddFoundException();
public PermissionsNoCanAddFoundException(string message);
public PermissionsNoCanAddFoundException(string message, Exception innerException);
```

# PropertiesAreNotUniqueException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class PropertiesAreNotUniqueException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → PropertiesAreNotUniqueException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public PropertiesAreNotUniqueException();
public PropertiesAreNotUniqueException(string message);
public PropertiesAreNotUniqueException(string message, Exception innerException);
```

# PropertyValidator Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class PropertyValidator
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → PropertyValidator

## Properties

```cs
public Regex PropertyNameValidationByReservedWordsRegex { get; };
```

# PropertyValue4ClassificationIsInvalidException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class PropertyValue4ClassificationIsInvalidException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → PropertyValue4ClassificationIsInvalidException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public PropertyValue4ClassificationIsInvalidException();
public PropertyValue4ClassificationIsInvalidException(string message);
public PropertyValue4ClassificationIsInvalidException(string message, Exception innerException);
```

# PropertyValueFormatException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class PropertyValueFormatException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → PropertyValueFormatException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public PropertyValueFormatException();
public PropertyValueFormatException(string message);
public PropertyValueFormatException(string message, Exception innerException);
```

# PropertyValueOverflowException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class PropertyValueOverflowException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → PropertyValueOverflowException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public PropertyValueOverflowException();
public PropertyValueOverflowException(string message);
public PropertyValueOverflowException(string message, Exception innerException);
```

# RelationshipTypeNotFoundException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class RelationshipTypeNotFoundException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → RelationshipTypeNotFoundException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public RelationshipTypeNotFoundException();
public RelationshipTypeNotFoundException(string faultMessage);
public RelationshipTypeNotFoundException(string message, Exception innerException);
```

# ReplicationException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ReplicationException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ReplicationException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public ReplicationException();
public ReplicationException(string faultMessage);
public ReplicationException(string message, Exception innerException);
```

# ResetDefaultLifecycleInfo Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ResetDefaultLifecycleInfo
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ResetDefaultLifecycleInfo

## Constructors

```cs
public ResetDefaultLifecycleInfo();
```

## Properties

```cs
public string NewLifecycleId { get; set; };
public string NewLifecycleStateId { get; set; };
public string OldLifecycleId { get; set; };
public string OldLifecycleStateId { get; set; };
```

# RevisionValueNotFoundException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class RevisionValueNotFoundException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → RevisionValueNotFoundException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public RevisionValueNotFoundException();
public RevisionValueNotFoundException(string faultMessage);
public RevisionValueNotFoundException(string message, Exception innerException);
```

# ServerConfigException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ServerConfigException : System.Exception
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → ServerConfigException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public ServerConfigException();
public ServerConfigException(string message);
public ServerConfigException(string message, Exception innerException);
```

# ServerEnvironment Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ServerEnvironment
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ServerEnvironment

## Methods

```cs
public string GetTempFolderPath();
public string TransformUrl(string inputUrl, bool forServer);
public string TransformUrl(string inputUrl, NameValueCollection table, bool forServer);
```

# ServerLocaleCannotBeDetectedException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ServerLocaleCannotBeDetectedException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ServerLocaleCannotBeDetectedException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public ServerLocaleCannotBeDetectedException();
public ServerLocaleCannotBeDetectedException(string faultMessage);
public ServerLocaleCannotBeDetectedException(string message, Exception innerException);
```

# SPHttpHandler Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class SPHttpHandler : System.IDisposable, System.Web.IHttpHandler
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → SPHttpHandler

Implements [IDisposable](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable), [IHttpHandler](https://docs.microsoft.com/en-us/dotnet/api/system.web.ihttphandler)

## Constructors

```cs
public SPHttpHandler();
```

## Properties

```cs
public bool IsReusable { get; };
```

## Methods

```cs
public void Dispose();
public ICredentials GetDedicatedUserCredentials();
public void ProcessRequest(HttpContext context);
```

# Startup Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class Startup : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → Startup

## Methods

```cs
public void debuglog(string reason, object msg);
public void InnovatorServerMain();
```

# StructureBrowser Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class StructureBrowser : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → StructureBrowser

## Constructors

```cs
public StructureBrowser(ref CallContext callContext);
```

## Fields

```cs
public Dictionary<String, String[]> itemPropertiesToSelect;
public Dictionary<String, String[]> itemTypeRelshipsToSelect;
public Dictionary<String, String[]> polyItemSourcesToSelect;
public Dictionary<String, String[]> relshipPropertiesToSelect;
```

## Properties

```cs
public string differentColor { get; set; };
public string differentRevisionsColor { get; set; };
public string equalColor { get; set; };
```

## Methods

```cs
public string CompareItems(string itemTypeName, string itemId, string compareToId, int levelsToSelect);
public string CompareItems(string itemTypeName, string itemId, string compareToItemTypeName, string compareToId, int levelsToSelect);
public void CompareStructureItems(StructureItem aItem, StructureItem bItem);
public string GetItemsForStructureBrowser(string itemTypeName, string itemId, string compareToItemTypeName, string compareToId, int levelsToSelect);
public string GetItemStructure(string itemTypeName, string itemId, int levelsToSelect);
public StructureItem GetItemTree(string itemTypeName, string itemId, int levelsToSelect);
public StructureItem GetNewStructureItem(string itemTypeName, InnovatorDataSet rs);
public StructureItem GetSingleStructureItem(XmlElement itemTypeInfo, string itemId, string uniqueId);
public string GetStructureOfItem(string itemTypeName, string itemId, int levelsToSelect);
public string GetXML(StructureItem rootItem);
public void SetStructureItemProperty(ref StructureItem item, string propName, string propValue, bool deep);
```

# StructureItem Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class StructureItem
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → StructureItem

Attributes [XmlRootAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.xml.serialization.xmlrootattribute), [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public StructureItem();
public StructureItem(InnovatorDataSet rs);
public StructureItem(string id, InnovatorDataSet rs);
```

## Properties

```cs
public string ColorsDifferent { get; set; };
public string ColorsDifferentRevisions { get; set; };
public string ColorsEqual { get; set; };
public string Config_id { get; set; };
public string ConfigId { get; set; };
public StructureItem FirstNode { get; };
public string Generation { get; set; };
public StructureItem i_child { get; };
public StructureItem i_last_child { get; };
public StructureItem i_next { get; };
public StructureItem i_parent { get; };
public StructureItem i_prev { get; };
public string Icon { get; set; };
public string Id { get; set; };
public int Index { get; };
public string this[string key] { get; set; };
public string ItemTypeLabel { get; set; };
public string ItemTypeName { get; set; };
public string Keyed_name { get; set; };
public string KeyedName { get; set; };
public StructureItem LastNode { get; };
public bool Loaded { get; set; };
public string Major_rev { get; set; };
public string MajorRev { get; set; };
public StructureItem NextNode { get; };
public StructureItemCollection Nodes { get; };
public StructureItem Parent { get; };
public StructureItem PrevNode { get; };
public string RelationshipTypeName { get; set; };
public string Source_id { get; set; };
public string SourceId { get; set; };
public string Text_color { get; set; };
public string TextColor { get; set; };
```

## Methods

```cs
public StructureItem AddChildItem(StructureItem node);
public object Clone();
public int CompareTo(StructureItem other);
public void CompareTo(StructureItem other, bool withChildItems);
public int GetItemCount(bool includeSubtrees);
public string ToString();
public string ToString(bool includeSubtrees);
```

# StructureItemCollection Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class StructureItemCollection
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → StructureItemCollection

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Properties

```cs
public int Count { get; };
public StructureItem this[int index] { get; };
```

## Methods

```cs
public int Add(StructureItem node);
public void AddRange(StructureItem[] nodes);
```

# SuccessfulLoginEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class SuccessfulLoginEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → SuccessfulLoginEventArgs

## Properties

```cs
public string LoginName { get; };
```

# SystemEventLogger Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class SystemEventLogger
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → SystemEventLogger

## Methods

```cs
public void CreateSystemLogRecord(string eventType, string methodName, string loginName, string comment);
```

# TagIsNotFoundInRequestException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class TagIsNotFoundInRequestException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → TagIsNotFoundInRequestException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public TagIsNotFoundInRequestException();
public TagIsNotFoundInRequestException(string faultMessage);
public TagIsNotFoundInRequestException(string message, Exception innerException);
```

# TagItemIsNotFoundInRequestException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class TagItemIsNotFoundInRequestException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → TagItemIsNotFoundInRequestException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public TagItemIsNotFoundInRequestException();
public TagItemIsNotFoundInRequestException(string faultMessage);
public TagItemIsNotFoundInRequestException(string message, Exception innerException);
```

# TagItemIsNotFoundInResponseException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class TagItemIsNotFoundInResponseException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → TagItemIsNotFoundInResponseException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public TagItemIsNotFoundInResponseException();
public TagItemIsNotFoundInResponseException(string faultMessage);
public TagItemIsNotFoundInResponseException(string message, Exception innerException);
```

# Tasks Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class Tasks : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → Tasks

# TokenTimeoutException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class TokenTimeoutException : Aras.Server.Core.AuthenticationBrokerValidationException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → AuthenticationBrokerValidationException → TokenTimeoutException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public TokenTimeoutException();
public TokenTimeoutException(string message);
public TokenTimeoutException(string message, Exception exception);
```

## Properties

```cs
public string Message { get; };
```

# Transaction Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class Transaction : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → Transaction

## Methods

```cs
public void TransactionExecutePostMethods();
public void TransactionSendPromoteEmails();
public void TransactionSendWorkflowEmails();
```

# Transformation Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class Transformation : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → Transformation

## Methods

```cs
public string Substitution(string body, bool doEscape4Xml, string matchName, XmlElement xmlDom);
public string SubstitutionStage1(ref string body);
```

# UpdateCheckSettings Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class UpdateCheckSettings
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → UpdateCheckSettings

## Constructors

```cs
public UpdateCheckSettings();
```

## Properties

```cs
public int Interval { get; };
```

# UpdateItemProxy Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class UpdateItemProxy : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → UpdateItemProxy

## Methods

```cs
public void UpdateItem(XmlDocument itemDom, XmlDocument responseDom);
```

# UserInfo Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class UserInfo : Aras.IOME.ICacheable
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → UserInfo

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

Implements ICacheable

## Properties

```cs
public string Id { get; };
public string LoginName { get; };
public bool LogOnEnabled { get; };
```

## Methods

```cs
public string[] GetGuidsItemDependsOn();
```

# Utilities Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class Utilities : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → Utilities

## Methods

```cs
public void ApplyAML(XmlDocument amlDom, XmlDocument passedResponseDom);
public void ApplySoapAction(string soapAction, XmlDocument inDom, XmlDocument outDom, bool securityCheck);
public void CreateFolder(string path);
public void CreateSystemLogRecord(string eventType, string methodName, string loginName, string comment);
public void DeleteUsers(XmlDocument inDom, XmlDocument outDom);
public bool FileExists(string filePath);
public bool FolderExists(string folderPath);
public string GetIdentityIdByUserId(string userId);
public string GetIdentityNameByIdentityId(string identityId);
public string GetIdentityNameByUserId(string userId);
public string GetLogsFolderPath();
public string GetSystemIdentity(string systemIdentityName, XmlElement item);
public void GetUsersList(XmlDocument inDom, XmlDocument outDom);
public string GetVarValue(string name, string defaultValue);
public static bool IsIdValid(string itemId, bool doThrowException);
public bool IsPropertyNameValid(ref string propertyName);
public void log(string fileName, string msg);
public void LogMessage(XmlDocument inDom, XmlDocument outDom);
public string mapfilename(string fileName);
public void SaveBinaryData(string fileName, byte[] byteArray);
public void SaveTextData(string fileName, string text2Save, bool append2File);
public string SetPropertyStyle(ref string css, ref string propName, ref string styleName, ref string styleVal);
public static int TickDiff(int endTicks, int startTicks);
public string transform_url(string inputUrl, NameValueCollection table, bool forServer);
public string TransformUrl(string inputUrl, NameValueCollection table, bool forServer);
public void TransformVaultServerURL(XmlDocument inDom, XmlDocument outDom);
public void WriteDebug(string debugFile, string text);
public void WriteLog(string logFile, string text);
```

# Variables Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class Variables : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → Variables

## Fields

```cs
public const string CountLicensesVarId = @"240291675754464CB9E0288C17D8A02B";
public const string CreatePrivateKeyVarId = @"83DECDA1E04E4505B28B17658AD1D934";
```

## Properties

```cs
public InnovatorDatabase InnDatabase { get; };
```

## Methods

```cs
public int GetActiveUsersCount(IInnovatorDatabase innovatorDatabase);
public string GetAuthUserID();
public string GetFrameworkLicenseKey();
public LicenseType GetLicenseType();
public string GetLoginName();
public string GetServerLocale(bool isCaching);
public string GetServerName();
public string GetUserID();
public string GetUserIPAddr();
```

# VersionInfoContentException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class VersionInfoContentException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → VersionInfoContentException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public VersionInfoContentException();
public VersionInfoContentException(string faultMessage);
public VersionInfoContentException(string message, Exception innerException);
```

# Workflow Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class Workflow : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → Workflow

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

## Methods

```cs
public void BuildProcessReport(XmlDocument itemDom, XmlDocument responseDom);
public void cancelWorkflow(ref XmlDocument itemDom, ref XmlDocument responseDom);
public void CloseWorkflow(ref XmlDocument inDom, ref XmlDocument responseDom);
public void EvaluateActivity(ref XmlDocument itemDom, ref XmlDocument responseDom);
public void ExecuteEscalations(XmlDocument itemDom, XmlDocument responseDom);
public void ExecuteReminders(XmlDocument itemDom, XmlDocument responseDom);
public void GetAssignedActivities(XmlDocument inDom, XmlDocument outDom);
public void InstantiateWorkflow(ref XmlDocument inDom, ref XmlDocument outDom);
public void InstantiateWorkflowInternal(XmlDocument inDom, XmlDocument outDom);
public void StartWorkflow(ref XmlDocument itemDom, ref XmlDocument responseDom);
public void ValidateWorkflowMap(ref XmlDocument itemDom, ref XmlDocument responseDom);
```

# WrongCacheRegistrationException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class WrongCacheRegistrationException : System.Exception
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → WrongCacheRegistrationException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public WrongCacheRegistrationException();
public WrongCacheRegistrationException(string message);
public WrongCacheRegistrationException(string message, Exception ex);
```

# WrongTokenFormatException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class WrongTokenFormatException : Aras.Server.Core.AuthenticationBrokerValidationException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → AuthenticationBrokerValidationException → WrongTokenFormatException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

## Constructors

```cs
public WrongTokenFormatException();
public WrongTokenFormatException(string message);
public WrongTokenFormatException(string message, Exception exception);
```

## Properties

```cs
public string Message { get; };
```

# XML Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class XML : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → XML

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

## Methods

```cs
public static XmlDocument CreateNewXMLDocument();
public static XmlDocument CreateNewXMLDocument(string xmlString);
public string Escape4XML(string xmlString);
public string GetFaultActor(XmlDocument dom);
public string GetItemProperty(XmlNode node, string elementXPath);
public string GetRelId(XmlElement parentItem, string tagName);
public XmlDocument GetTemplate(string template);
public bool HasFault(XmlDocument dom, bool ignoreZeroFaultCode);
public static bool IsItemPropertyNull(ref XmlElement node, ref string elementName);
public void LoadTemplate(XmlDocument outDom, string template);
public XmlElement MakeBody(XmlDocument xmlDom);
public XmlElement MakeBody(XmlDocument xmlDom, bool useI18NNamespace);
public static XmlNode MakeResponseId(XmlDocument xml, string id);
public void MakeResponseMessage(XmlDocument xmlDom, string msg);
public XmlElement SelectOrAppendMessage(XmlDocument xmlDom);
public void SetItemPropertyAttribute(XmlElement item, string propertyName, string attribute, string value);
public static void SetItemPropertyNull(ref XmlElement node, ref string element, bool setNullFlag);
public static void SetItemPropertyNullInternal(XmlElement node, string element, bool setNullFlag);
public void SetResult(ref XmlDocument xmlDom, ref string resultText);
public string WrapInEnvelope(string xmlToWrap);
```

# XmlProxy Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class XmlProxy : Aras.Server.Core.XML
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → XML → XmlProxy

## Methods

```cs
public XmlElement CreateItemProperty(XmlElement node, string element);
public XmlElement CreateNewItem(string itemTypeName, ref XmlDocument itemDom);
public XmlDocument CreateXMLDocument();
public XmlDocument CreateXMLDocument(string ldstr);
public long GetFaultCode(ref XmlDocument dom);
public string GetFaultDetails(ref XmlDocument dom);
public string GetFaultString(ref XmlDocument dom);
public static string GetNodeElement(XmlNode anode, string elementXPath);
public XmlElement GetRequestItem(ref XmlDocument dom);
public XmlElement GetResponseItem(XmlDocument responseDom);
public bool IsItemPropertyExist(ref XmlElement node, ref string elementXPath);
public static XmlElement MakeBorders(XmlDocument xmlDom);
public XmlElement MakeBorders(ref XmlDocument xmlDom, bool useI18NNamespace);
public bool RemoveItemProperty(ref XmlElement node, ref string element);
public void SetErrorMessage(XmlDocument xmlDom, long faultCode, string faultString);
public void SetErrorMessage(XmlDocument xmlDom, long faultCode, string detail, string faultString);
public void SetItemProperty(ref XmlElement node, ref string element, ref string value);
public void SetNodeElement(ref XmlElement node, ref string element, ref string value);
public void SetNodeElementAttribute(ref XmlElement node, ref string element, ref string attribute, ref string value);
```
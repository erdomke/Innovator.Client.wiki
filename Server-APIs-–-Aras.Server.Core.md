# ActivityIsClonedAlreadyException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ActivityIsClonedAlreadyException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class ActivityIsClonedAlreadyException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public ActivityIsClonedAlreadyException();
  public ActivityIsClonedAlreadyException(string faultMessage);
  public ActivityIsClonedAlreadyException(string message, Exception exception);
}
```

# AddItemProxy Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → AddItemProxy

```cs
public class AddItemProxy : Aras.Server.Core.CCProxy
{

  // Methods
  public void AddItem(ref XmlDocument itemDom, ref XmlDocument responseDom);
}
```

# AfterVersionEventArgs Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → AfterVersionEventArgs

```cs
public class AfterVersionEventArgs
{

  // Properties
  public string NewItemId { get; }
}
```

# AlreadyLoggedInException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → AlreadyLoggedInException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class AlreadyLoggedInException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public AlreadyLoggedInException();
  public AlreadyLoggedInException(string message);
  public AlreadyLoggedInException(string message, Exception exception);
}
```

# AmbiguousCriteriaException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → AmbiguousCriteriaException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class AmbiguousCriteriaException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public AmbiguousCriteriaException();
  public AmbiguousCriteriaException(string faultMessage);
  public AmbiguousCriteriaException(string message, Exception innerException);
}
```

# ApplyItemProxy Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → ApplyItemProxy

```cs
public class ApplyItemProxy : Aras.Server.Core.CCProxy
{

  // Properties
  public InnovatorDatabase InnDatabase { get; }

  // Methods
  public void ApplyItem(ref XmlDocument inDom, ref XmlDocument outDom);
  public void ApplyMethod(ref XmlDocument inDom, ref XmlDocument outDom);
  public void ApplySQL(ref XmlDocument inDom, ref XmlDocument passedOutDom);
  public void EditItem(XmlDocument itemDom, XmlDocument responseDom);
  public bool ExecuteMethodByName(ref XmlDocument inDom, ref XmlDocument outDom, ref string methodName);
  public bool ExecuteMethodByName(ref XmlDocument inDom, ref XmlDocument outDom, ref string methodName, ref bool mustBeCalled);
}
```

# AttributeIdIsMissingException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → AttributeIdIsMissingException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class AttributeIdIsMissingException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public AttributeIdIsMissingException();
  public AttributeIdIsMissingException(string faultMessage);
  public AttributeIdIsMissingException(string message, Exception innerException);
}
```

# AuthenticationBrokerValidationException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → AuthenticationBrokerValidationException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class AuthenticationBrokerValidationException : System.Exception
{
  // Constructors
  public AuthenticationBrokerValidationException();
  public AuthenticationBrokerValidationException(string message);
  public AuthenticationBrokerValidationException(string message, Exception exception);
}
```

# BaseHttpHandler Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Control](https://docs.microsoft.com/en-us/dotnet/api/system.web.ui.control) → [TemplateControl](https://docs.microsoft.com/en-us/dotnet/api/system.web.ui.templatecontrol) → [Page](https://docs.microsoft.com/en-us/dotnet/api/system.web.ui.page) → BaseHttpHandler

```cs
public class BaseHttpHandler : System.Web.UI.Page
{
  // Constructors
  public BaseHttpHandler();
}
```

# CacheMethodInfo Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CacheMethodInfo

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

Implements ICacheable

```cs
public class CacheMethodInfo : Aras.IOME.ICacheable
{

  // Methods
  public string[] GetGuidsItemDependsOn();
}
```

# CacheSegmentType Enum

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum) → CacheSegmentType

```cs
public enum CacheSegmentType
{
  Metadata = 0,
  Application = 1,
}
```

# CallContext Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CallContext

Implements [IDisposable](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable)

```cs
public class CallContext : System.IDisposable
{
  // Constructors
  public CallContext(HttpApplication application);
  public CallContext(HttpContext context);

  // Properties
  public AddItemProxy AddItem { get; }
  public HttpApplicationState Application { get; }
  public ApplyItemProxy ApplyItem { get; }
  public ICachePublicAPI Cache { get; }
  public HttpContext Context { get; }
  public DB DB { get; }
  public Email Email { get; }
  public IEnvironmentAttributeModule EnvironmentAttributeModule { get; }
  public ErrorLookup ErrorLookup { get; }
  public ExportImport ExportImport { get; }
  public GetItemProxy GetItem { get; }
  public GetItemGrid GetItemGrid { get; }
  public GuidModule Guid { get; }
  public IIdentityModule Identity { get; }
  public ItemMethods ItemMethods { get; }
  public Lifecycle LifeCycle { get; }
  public Permissions Permissions { get; }
  public PropertyValidator PropertyValidator { get; }
  public IQueueProcessingModule QueueProcessingModule { get; }
  public HttpRequest Request { get; }
  public IContextState RequestState { get; }
  public HttpResponse Response { get; }
  public HttpServerUtility Server { get; }
  public ServerEnvironment ServerEnvironment { get; }
  public HttpSessionStateBase Session { get; }
  public IHttpSessionStateManager SessionStateManager { get; }
  public Startup Startup { get; }
  public SystemEventLogger SystemEventLogger { get; }
  public Tasks Tasks { get; }
  public ITokenProtectedFunctionsPublicAPI TokenProtectedFunctions { get; }
  public Transaction Transaction { get; }
  public Transformation Transformation { get; }
  public UpdateItemProxy UpdateItem { get; }
  public Utilities Utilities { get; }
  public Variables Variables { get; }
  public Workflow Workflow { get; }
  public XmlProxy XML { get; }

  // Methods
  public void Dispose();
}
```

# CCProxy Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy

```cs
public class CCProxy
{

  // Properties
  public CallContext CCO { get; }
  public InnovatorDatabase InnDatabase { get; }

  // Methods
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
}
```

# ClassificationCannotBeChangedException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ClassificationCannotBeChangedException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class ClassificationCannotBeChangedException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public ClassificationCannotBeChangedException();
  public ClassificationCannotBeChangedException(string message);
  public ClassificationCannotBeChangedException(string message, Exception exception);
}
```

# ClientLogOnPolicy Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ClientLogOnPolicy

```cs
public class ClientLogOnPolicy
{
  // Constructors
  public ClientLogOnPolicy(string allowedDomainNamesPattern, string allowedDomainUsersPattern, string deniedDomainUsersPattern);

  // Properties
  public string AllowedDomainNamesPattern { get; }
  public string AllowedDomainUsersPattern { get; }
  public string DeniedDomainUsersPattern { get; }
}
```

# ClientMethodInfo Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ClientMethodInfo

Implements ICacheable

```cs
public class ClientMethodInfo : Aras.IOME.ICacheable
{

  // Properties
  public string Id { get; }
  public string MethodCode { get; }
  public string MethodType { get; }
  public string Name { get; }

  // Methods
  public string[] GetGuidsItemDependsOn();
}
```

# CopiedItemInfo Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CopiedItemInfo

Implements [IEquatable\<CopiedItemInfo>](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1)

```cs
public class CopiedItemInfo : System.IEquatable<CopiedItemInfo>
{

  // Properties
  public string ItemTypeName { get; }
  public string NewId { get; }

  // Methods
  public bool Equals(CopiedItemInfo other);
}
```

# CryptographicException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → CryptographicException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class CryptographicException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public CryptographicException();
  public CryptographicException(string faultMessage);
  public CryptographicException(string message, Exception exception);
}
```

# CurrentStateIsNullException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → CurrentStateIsNullException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class CurrentStateIsNullException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public CurrentStateIsNullException();
  public CurrentStateIsNullException(string faultMessage);
  public CurrentStateIsNullException(string message, Exception exception);
}
```

# DB Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → DB

Implements [IDisposable](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable)

```cs
public class DB : Aras.Server.Core.CCProxy, System.IDisposable
{

  // Properties
  public Dictionary<InnovatorDatabase, Int32> ActiveDatabases { get; }
  public string DatabaseConnectType { get; set; }
  public string DatabaseName { get; }
  public InnovatorDatabase InnDatabase { get; set; }

  // Methods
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
}
```

# DBPrimaryKeyConstraintViolationException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → DBPrimaryKeyConstraintViolationException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class DBPrimaryKeyConstraintViolationException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public DBPrimaryKeyConstraintViolationException();
  public DBPrimaryKeyConstraintViolationException(string message);
  public DBPrimaryKeyConstraintViolationException(string message, Exception exception);
}
```

# DBUniqueConstraintViolationException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → DBUniqueConstraintViolationException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class DBUniqueConstraintViolationException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public DBUniqueConstraintViolationException();
  public DBUniqueConstraintViolationException(string message);
  public DBUniqueConstraintViolationException(string message, Exception exception);
}
```

# DBUniqueIndexViolationException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → DBUniqueIndexViolationException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class DBUniqueIndexViolationException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public DBUniqueIndexViolationException();
  public DBUniqueIndexViolationException(string message);
  public DBUniqueIndexViolationException(string message, Exception exception);
}
```

# Email Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → Email

```cs
public class Email : Aras.Server.Core.CCProxy
{

  // Methods
  public void SendEmailEx(ref XmlElement item, ref XmlElement emailElem, string identityName, ref XmlDocument responseDom);
  public void SendEmailExternal(ref XmlDocument itemDom, ref XmlDocument responseDom);
  public void SendEmailToIdentity(ref string toIdentity, ref string subject, ref string body, ref string fromUser);
  public void SendEmailToIdentityEx(ref string toIdentity, ref string subject, ref string plainBody, ref string htmlBody, ref string fromUser);
  public void setup_smtpmail_server_and_send(MailMessage msg);
  public void SetupSmtpMailServerAndSend(MailMessage msg);
}
```

# ErrorLookup Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → ErrorLookup

```cs
public class ErrorLookup : Aras.Server.Core.CCProxy
{

  // Methods
  public string Lookup(string name);
  public string Lookup(string name, string par1);
  public string Lookup(string name, object[] parameters);
  public string Lookup(string name, string par1, string par2);
  public string Lookup(string name, object par1, string par2, string par3);
}
```

# ExportImport Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → ExportImport

```cs
public class ExportImport : Aras.Server.Core.CCProxy
{

  // Methods
  public void AddFileToRename(string fileId, string newFileName, XmlDocument resultDom);
  public void CopyItem(ref XmlDocument inDom, ref XmlDocument outDom);
  public void CopyItem2(ref XmlDocument itemDom, ref XmlDocument responseDom);
  public void CopyItem2Internal(XmlDocument itemDom, XmlDocument responseDom);
  public void CopyItemEx(ref XmlDocument itemDom, ref XmlDocument passedResponseDom);
  public void RenamePhysicalFiles(XmlDocument outDom);
  public void RestoreRenamedFiles(XmlDocument outDom);
}
```

# FailedLoginEventArgs Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → FailedLoginEventArgs

```cs
public class FailedLoginEventArgs
{

  // Properties
  public string LoginName { get; }
}
```

# FeatureTreeInfo Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → FeatureTreeInfo

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class FeatureTreeInfo
{
  // Constructors
  public FeatureTreeInfo();

  // Fields
  public Nullable<DateTime> modified_on;
}
```

# GetItemGrid Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → GetItemGrid

```cs
public class GetItemGrid : Aras.Server.Core.CCProxy
{

  // Methods
  public void PopulateRelationshipsTables(XmlDocument inDom, XmlDocument outDom);
}
```

# GetItemProxy Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → GetItemProxy

```cs
public class GetItemProxy : Aras.Server.Core.CCProxy
{

  // Methods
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
}
```

# GuidModule Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → GuidModule

```cs
public class GuidModule
{

  // Methods
  public static bool IsIdValid(string itemId, bool doThrowException);
}
```

# ICachePublicAPI Interface

```cs
public interface ICachePublicAPI
{

  // Methods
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
}
```

# IContextState Interface

```cs
public interface IContextState
{

  // Properties
  public int Count { get; }
  public object this[object key] { get; set; }

  // Methods
  public void Add(object key, object value);
  public void Clear();
  public bool Contains(object key);
  public void Remove(object key);
}
```

# IdentityInfo Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → IdentityInfo

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class IdentityInfo
{

  // Properties
  public string Id { get; }
  public string Name { get; }
}
```

# IExceptionDetail Interface

```cs
public interface IExceptionDetail
{

  // Properties
  public string GetNameOfDetail { get; }

  // Methods
  public IXPathNavigable ToXmlElement(IXPathNavigable faultDom);
}
```

# IHttpSessionStateManager Interface

```cs
public interface IHttpSessionStateManager
{

  // Methods
  public void AquireExclusiveLock();
}
```

# IIdentityModule Interface

```cs
public interface IIdentityModule
{

  // Methods
  public string GetIdentityIdByName(string name);
  public string GetIdentityIdByUserId(string userId);
  public string GetIdentityNameByIdentityId(string identityId);
  public string GetIdentityNameByUserId(string userId);
  public string GetSystemIdentity(string systemIdentityName, XmlElement item);
  public string GetUserAliases(string userId);
}
```

# IInnovatorDatabase Interface

```cs
public interface IInnovatorDatabase
{

  // Properties
  public int CommandTimeout { get; set; }
  public ConnectionState ConnectionState { get; }
  public string DatabaseServerName { get; }
  public string EngineEdition { get; }
  public bool HasActiveTransaction { get; }

  // Methods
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
}
```

# IInnovatorDatabaseCommonInteractions Interface

Implements [IDisposable](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable)

```cs
public interface IInnovatorDatabaseCommonInteractions : System.IDisposable
{

  // Properties
  public ConnectionState ConnectionState { get; }
  public SqlConnection CurrentConnection { get; }
  public SqlTransaction CurrentTransaction { get; }
  public bool HasActiveTransaction { get; }

  // Methods
  public void BeginTransaction();
  public void BeginTransaction(IsolationLevel isolationLevel);
  public void CloseConnection();
  public void CommitTransaction();
  public void OpenConnection();
  public void RollbackAndClose();
  public void RollbackTransaction();
}
```

# IInnovatorServerMethod Interface

```cs
public interface IInnovatorServerMethod
{

  // Methods
  public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, XmlDocument outDom);
}
```

# ILocker Interface

```cs
public interface ILocker
{

  // Methods
  public void ReleaseLock(object lockObject);
  public object TryGetLock(string key, ref bool lockTaken);
}
```

# IncompatiblePasswordHashAlgorithmException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → InnovatorServerAuthenticationException → IncompatiblePasswordHashAlgorithmException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class IncompatiblePasswordHashAlgorithmException : Aras.Server.Core.InnovatorServerAuthenticationException
{
  // Constructors
  public IncompatiblePasswordHashAlgorithmException();
  public IncompatiblePasswordHashAlgorithmException(string message);
  public IncompatiblePasswordHashAlgorithmException(string message, Exception exception);

  // Methods
  public void ToSoapFault(XmlDocument faultDom);
}
```

# IncorrectFileIdException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → AuthenticationBrokerValidationException → IncorrectFileIdException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class IncorrectFileIdException : Aras.Server.Core.AuthenticationBrokerValidationException
{
  // Constructors
  public IncorrectFileIdException();
  public IncorrectFileIdException(string message);
  public IncorrectFileIdException(string message, Exception exception);

  // Properties
  public string Message { get; }
}
```

# InnovatorApplication Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → InnovatorApplication

```cs
public abstract class InnovatorApplication
{

  // Methods
  public static XmlDocument ServerInfoXmlDom(CallContext callContext);
}
```

# InnovatorDatabase Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → InnovatorDatabase

Implements [IDisposable](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable), IInnovatorDatabase

```cs
public abstract class InnovatorDatabase : System.IDisposable, Aras.Server.Core.IInnovatorDatabase
{

  // Properties
  public int CommandTimeout { get; set; }
  public ConnectionState ConnectionState { get; }
  public string DatabaseServerName { get; }
  public string EngineEdition { get; }
  public bool HasActiveTransaction { get; }

  // Methods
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
}
```

# InnovatorDatabaseException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorDatabaseException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class InnovatorDatabaseException : System.Exception
{
  // Constructors
  public InnovatorDatabaseException();
  public InnovatorDatabaseException(string msg);
  public InnovatorDatabaseException(string msg, Exception innerException);
}
```

# InnovatorDatabaseInteractor Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → InnovatorDatabaseInteractor

Implements IInnovatorDatabaseCommonInteractions

```cs
public abstract class InnovatorDatabaseInteractor : Aras.Server.Core.IInnovatorDatabaseCommonInteractions
{

  // Properties
  public ConnectionState ConnectionState { get; }
  public string ConnectionString { get; }
  public SqlConnection CurrentConnection { get; }
  public SqlTransaction CurrentTransaction { get; }
  public IsolationLevel DbIsolationLevel { get; }
  public bool HasActiveTransaction { get; }
  public bool IsDebugMode { get; }

  // Methods
  public void BeginTransaction();
  public abstract void BeginTransaction(IsolationLevel isolationLevel);
  public abstract void CloseConnection();
  public abstract void CommitTransaction();
  public void Dispose();
  public abstract void OpenConnection();
  public abstract void RollbackAndClose();
  public abstract void RollbackTransaction();
}
```

# InnovatorDataSet Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → InnovatorDataSet

Implements [IDisposable](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable)

```cs
public class InnovatorDataSet : System.IDisposable
{
  // Constructors
  public InnovatorDataSet(DataSet dataSet);

  // Properties
  public bool Eof { get; }
  public int FieldCount { get; }
  public Array Fields { get; }
  public bool HasRows { get; }
  public object this[int index] { get; set; }
  public object this[string index] { get; set; }
  public object this[int index, object ifNullValue] { get; }
  public object this[string index, object ifNullValue] { get; }
  public int RowsNumber { get; }

  // Methods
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
}
```

# InnovatorDBCommandParameterCollection Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → InnovatorDBCommandParameterCollection

```cs
public class InnovatorDBCommandParameterCollection
{
}
```

# InnovatorException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorException

Attributes [ObsoleteAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.obsoleteattribute), [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class InnovatorException : System.Exception
{
  // Constructors
  public InnovatorException();

  // Fields
  public string detail;
  public string faultactor;
  public string faultcode;
  public string faultstring;
  public string serverMessageXml;
}
```

# InnovatorGlobal Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [HttpApplication](https://docs.microsoft.com/en-us/dotnet/api/system.web.httpapplication) → InnovatorGlobal

```cs
public class InnovatorGlobal : System.Web.HttpApplication
{
  // Constructors
  public InnovatorGlobal();
}
```

# InnovatorServerAuthenticationException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → InnovatorServerAuthenticationException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class InnovatorServerAuthenticationException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public InnovatorServerAuthenticationException();
  public InnovatorServerAuthenticationException(string message);
  public InnovatorServerAuthenticationException(string message, Exception innerException);

  // Methods
  public void GetObjectData(SerializationInfo info, StreamingContext context);
  public void ToSoapFault(XmlDocument faultDom);
}
```

# InnovatorServerConfig Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ServerConfig → InnovatorServerConfig

```cs
public class InnovatorServerConfig : Aras.Web.Configuration.ServerConfig
{

  // Properties
  public ClientLogOnPolicy ClientLogOnPolicy { get; }

  // Methods
  public string GetDBListAsXml();
  public object GetOperatingParameter(string parameterName, object defaultValue);
  public static InnovatorServerConfig GetServerConfig();
  public XmlDocument GetXmlConfig();
}
```

# InnovatorServerException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class InnovatorServerException : System.Exception
{
  // Constructors
  public InnovatorServerException();
  public InnovatorServerException(XmlNode faultDom);
  public InnovatorServerException(string message);
  public InnovatorServerException(string message, Exception innerException);

  // Methods
  public void GetObjectData(SerializationInfo info, StreamingContext context);
  public void ToSoapFault(XmlDocument faultDom);
}
```

# InnovatorSQLServerDatabase Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → InnovatorDatabase → InnovatorSQLServerDatabase

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute), [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

```cs
public class InnovatorSQLServerDatabase : Aras.Server.Core.InnovatorDatabase
{
  // Constructors
  public InnovatorSQLServerDatabase(XmlElement dbConnectionNode);

  // Properties
  public string DatabaseServerName { get; }
  public string EngineEdition { get; }

  // Methods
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
}
```

# InnovatorSQLServerDatabaseInteractor Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → InnovatorDatabaseInteractor → InnovatorSQLServerDatabaseInteractor

```cs
public class InnovatorSQLServerDatabaseInteractor : Aras.Server.Core.InnovatorDatabaseInteractor
{
  // Constructors
  public InnovatorSQLServerDatabaseInteractor(string connectionString, IsolationLevel isolationLevel);
  public InnovatorSQLServerDatabaseInteractor(string connectionString, IsolationLevel isolationLevel, bool isDebugMode);

  // Properties
  public ConnectionState ConnectionState { get; }
  public bool HasActiveTransaction { get; }

  // Methods
  public void BeginTransaction(IsolationLevel isolationLevel);
  public void CloseConnection();
  public void CommitTransaction();
  public void OpenConnection();
  public void RollbackAndClose();
  public void RollbackTransaction();
}
```

# InsufficientPermissionsException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → InsufficientPermissionsException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class InsufficientPermissionsException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public InsufficientPermissionsException();
  public InsufficientPermissionsException(string message);
  public InsufficientPermissionsException(string message, Exception innerException);
}
```

# InvalidEffectiveDateValueException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → InvalidEffectiveDateValueException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class InvalidEffectiveDateValueException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public InvalidEffectiveDateValueException();
  public InvalidEffectiveDateValueException(string message);
  public InvalidEffectiveDateValueException(string message, Exception innerException);
}
```

# InvalidIsolationLevelException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → InvalidIsolationLevelException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class InvalidIsolationLevelException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public InvalidIsolationLevelException();
  public InvalidIsolationLevelException(string faultMessage);
  public InvalidIsolationLevelException(string message, Exception innerException);
}
```

# InvalidSuperUserIdException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → InvalidSuperUserIdException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class InvalidSuperUserIdException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public InvalidSuperUserIdException();
  public InvalidSuperUserIdException(string faultMessage);
  public InvalidSuperUserIdException(string message, Exception innerException);
}
```

# InvalidWhereClauseException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → InvalidWhereClauseException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class InvalidWhereClauseException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public InvalidWhereClauseException();
  public InvalidWhereClauseException(string message);
  public InvalidWhereClauseException(string faultMessage, Exception innerException);
}
```

# IOMConnection Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ServerConnectionBase → IOMConnection

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

```cs
public class IOMConnection : Aras.IOM.ServerConnectionBase
{

  // Fields
  public CallContext CCO;

  // Methods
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
}
```

# IOnAddServerMethod Interface

```cs
public interface IOnAddServerMethod
{

  // Methods
  public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnAddEventArgs eventData, XmlDocument outDom);
}
```

# IOnAfterAddServerMethod Interface

```cs
public interface IOnAfterAddServerMethod
{

  // Methods
  public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnAfterAddEventArgs eventData, XmlDocument outDom);
}
```

# IOnAfterCopyServerMethod Interface

```cs
public interface IOnAfterCopyServerMethod
{

  // Methods
  public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnAfterCopyEventArgs eventData, XmlDocument outDom);
}
```

# IOnAfterDeleteServerMethod Interface

```cs
public interface IOnAfterDeleteServerMethod
{

  // Methods
  public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnAfterDeleteEventArgs eventData, XmlDocument outDom);
}
```

# IOnAfterPromoteServerMethod Interface

```cs
public interface IOnAfterPromoteServerMethod
{

  // Methods
  public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnAfterPromoteEventArgs eventData, XmlDocument outDom);
}
```

# IOnAfterResetLifecycleServerMethod Interface

```cs
public interface IOnAfterResetLifecycleServerMethod
{

  // Methods
  public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnAfterResetLifecycleEventArgs eventData, XmlDocument outDom);
}
```

# IOnAfterSyncAddServerMethod Interface

```cs
public interface IOnAfterSyncAddServerMethod
{

  // Methods
  public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnAfterSyncAddEventArgs eventData, XmlDocument outDom);
}
```

# IOnAfterSyncUpdateServerMethod Interface

```cs
public interface IOnAfterSyncUpdateServerMethod
{

  // Methods
  public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnAfterSyncUpdateEventArgs eventData, XmlDocument outDom);
}
```

# IOnAfterUpdateServerMethod Interface

```cs
public interface IOnAfterUpdateServerMethod
{

  // Methods
  public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnAfterUpdateEventArgs eventData, XmlDocument outDom);
}
```

# IOnAfterVersionServerMethod Interface

```cs
public interface IOnAfterVersionServerMethod
{

  // Methods
  public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, AfterVersionEventArgs eventData, XmlDocument outDom);
}
```

# IOnBeforeDeleteServerMethod Interface

```cs
public interface IOnBeforeDeleteServerMethod
{

  // Methods
  public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnBeforeDeleteEventArgs eventData, XmlDocument outDom);
}
```

# IOnBeforePromoteServerMethod Interface

```cs
public interface IOnBeforePromoteServerMethod
{

  // Methods
  public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnBeforePromoteEventArgs eventData, XmlDocument outDom);
}
```

# IOnBeforeSyncUpdateServerMethod Interface

```cs
public interface IOnBeforeSyncUpdateServerMethod
{

  // Methods
  public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnBeforeSyncUpdateEventArgs eventData, XmlDocument outDom);
}
```

# IOnBeforeUpdateServerMethod Interface

```cs
public interface IOnBeforeUpdateServerMethod
{

  // Methods
  public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnBeforeUpdateEventArgs eventData, XmlDocument outDom);
}
```

# IOnDeleteServerMethod Interface

```cs
public interface IOnDeleteServerMethod
{

  // Methods
  public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnDeleteEventArgs eventData, XmlDocument outDom);
}
```

# IOnFailedLoginInnovatorServerMethod Interface

```cs
public interface IOnFailedLoginInnovatorServerMethod
{

  // Methods
  public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, FailedLoginEventArgs eventData, XmlDocument outDom);
}
```

# IOnGetServerMethod Interface

```cs
public interface IOnGetServerMethod
{

  // Methods
  public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnGetEventArgs eventData, XmlDocument outDom);
}
```

# IOnLogoutInnovatorServerMethod Interface

```cs
public interface IOnLogoutInnovatorServerMethod
{

  // Methods
  public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, LogoutEventArgs eventData, XmlDocument outDom);
}
```

# IOnPromoteServerMethod Interface

```cs
public interface IOnPromoteServerMethod
{

  // Methods
  public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnPromoteEventArgs eventData, XmlDocument outDom);
}
```

# IOnSuccessfulLoginInnovatorServerMethod Interface

```cs
public interface IOnSuccessfulLoginInnovatorServerMethod
{

  // Methods
  public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, SuccessfulLoginEventArgs eventData, XmlDocument outDom);
}
```

# IOnUpdateServerMethod Interface

```cs
public interface IOnUpdateServerMethod
{

  // Methods
  public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnUpdateEventArgs eventData, XmlDocument outDom);
}
```

# IQueueProcessingModule Interface

```cs
public interface IQueueProcessingModule
{

  // Methods
  public QueueProcessingCycle GetQueueProcessingCycle(XmlDocument inDom);
}
```

# ItemAnalysisException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ItemAnalysisException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class ItemAnalysisException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public ItemAnalysisException();
  public ItemAnalysisException(string faultMessage);
  public ItemAnalysisException(string faultMessage, Exception innerException);
}
```

# ItemCannotBeLockedException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ItemCannotBeLockedException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class ItemCannotBeLockedException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public ItemCannotBeLockedException();
  public ItemCannotBeLockedException(string message);
  public ItemCannotBeLockedException(string message, Exception innerException);
}
```

# ItemErrorException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → ItemErrorException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class ItemErrorException : System.Exception
{
  // Constructors
  public ItemErrorException();
  public ItemErrorException(Item error);
  public ItemErrorException(string message);
  public ItemErrorException(string message, Exception ex);

  // Properties
  public Item Error { get; }

  // Methods
  public void GetObjectData(SerializationInfo info, StreamingContext context);
}
```

# ItemIsAlreadyLockedException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ItemIsAlreadyLockedException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class ItemIsAlreadyLockedException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public ItemIsAlreadyLockedException();
  public ItemIsAlreadyLockedException(string message);
  public ItemIsAlreadyLockedException(string message, Exception innerException);
}
```

# ItemIsLockedBySomeoneElseException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ItemIsLockedBySomeoneElseException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class ItemIsLockedBySomeoneElseException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public ItemIsLockedBySomeoneElseException();
  public ItemIsLockedBySomeoneElseException(string message);
  public ItemIsLockedBySomeoneElseException(string message, Exception innerException);
}
```

# ItemIsLockedException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ItemIsLockedException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class ItemIsLockedException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public ItemIsLockedException();
  public ItemIsLockedException(string message);
  public ItemIsLockedException(string message, Exception innerException);
}
```

# ItemIsNotLockedException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ItemIsNotLockedException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class ItemIsNotLockedException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public ItemIsNotLockedException();
  public ItemIsNotLockedException(string message);
  public ItemIsNotLockedException(string message, Exception innerException);
}
```

# ItemMethods Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → ItemMethods

```cs
public class ItemMethods : Aras.Server.Core.CCProxy
{

  // Methods
  public void AddRelationship(ref XmlDocument relationshipDom, ref XmlDocument responseDom);
  public void GetAffectedItems(XmlDocument inDom, XmlDocument outDom);
  public bool isLocked(ref string itemTypeId, ref string itemId, ref XmlDocument outDom);
  public void LockItem(XmlDocument itemDom, XmlDocument responseDom);
  public void PurgeItem(XmlDocument inDom, XmlDocument outDom);
  public void UnlockItem(XmlDocument itemDom, XmlDocument responseDom);
}
```

# ItemNotAllowedForVersionException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ItemNotAllowedForVersionException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class ItemNotAllowedForVersionException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public ItemNotAllowedForVersionException();
  public ItemNotAllowedForVersionException(string faultMessage);
  public ItemNotAllowedForVersionException(string message, Exception innerException);
}
```

# ItemNotFoundException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ItemNotFoundException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class ItemNotFoundException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public ItemNotFoundException();
  public ItemNotFoundException(string message);
  public ItemNotFoundException(string message, Exception innerException);
}
```

# ItemTypeInfo Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ItemTypeInfo

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

Implements ICacheable

```cs
public class ItemTypeInfo : Aras.IOME.ICacheable
{

  // Methods
  public string[] GetGuidsItemDependsOn();
}
```

# ItemTypeNotFoundException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ItemTypeNotFoundException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class ItemTypeNotFoundException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public ItemTypeNotFoundException();
  public ItemTypeNotFoundException(string message);
  public ItemTypeNotFoundException(string message, Exception innerException);
}
```

# ItemTypeNotVersionableException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ItemTypeNotVersionableException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class ItemTypeNotVersionableException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public ItemTypeNotVersionableException();
  public ItemTypeNotVersionableException(string faultMessage);
  public ItemTypeNotVersionableException(string message, Exception innerException);
}
```

# ITokenProtectedFunctionsPublicAPI Interface

```cs
public interface ITokenProtectedFunctionsPublicAPI
{

  // Properties
  public string FunctionProtectionToken { get; }
}
```

# Lifecycle Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → Lifecycle

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

```cs
public class Lifecycle : Aras.Server.Core.CCProxy
{

  // Methods
  public void GetItemNextStates(XmlDocument inDom, XmlDocument outDom);
  public void PromoteItem(XmlDocument inDom, XmlDocument outDom);
  public void ResetLifecycle(ref XmlDocument inDom, ref XmlDocument outDom);
  public void SetDefaultLifecycle(ref XmlDocument inDom, ref XmlDocument outDom);
}
```

# LifeCycleMapInfo Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → LifeCycleMapInfo

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute), [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

Implements ICacheable

```cs
public class LifeCycleMapInfo : Aras.IOME.ICacheable
{

  // Properties
  public string Id { get; }
  public string Name { get; }
  public LifeCycleStateInfo StartState { get; }

  // Methods
  public string[] GetGuidsItemDependsOn();
}
```

# LifeCycleStateInfo Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → LifeCycleStateInfo

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute), [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

Implements ICacheable

```cs
public class LifeCycleStateInfo : Aras.IOME.ICacheable
{

  // Properties
  public string Id { get; }
  public string Name { get; }

  // Methods
  public string[] GetGuidsItemDependsOn();
}
```

# LifeCycleTransitionInfo Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → LifeCycleTransitionInfo

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

```cs
public class LifeCycleTransitionInfo
{

  // Properties
  public LifeCycleStateInfo FromState { get; }
  public string Id { get; }
  public LifeCycleMapInfo LifeCycleMap { get; }
  public IdentityInfo Role { get; }
  public LifeCycleStateInfo ToState { get; }
}
```

# ListInfo Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ListInfo

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

Implements ICacheable

```cs
public class ListInfo : Aras.IOME.ICacheable
{

  // Methods
  public string[] GetGuidsItemDependsOn();
}
```

# LogoutEventArgs Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → LogoutEventArgs

```cs
public class LogoutEventArgs
{

  // Properties
  public string LoginName { get; }
}
```

# MacPolicyException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → MacPolicyException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class MacPolicyException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public MacPolicyException();
  public MacPolicyException(string faultMessage);
  public MacPolicyException(string message, Exception innerException);
}
```

# MissingCriteriaException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → MissingCriteriaException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class MissingCriteriaException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public MissingCriteriaException();
  public MissingCriteriaException(string faultMessage);
  public MissingCriteriaException(string message, Exception innerException);
}
```

# ModuleParseToDate Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ModuleParseToDate

```cs
public abstract class ModuleParseToDate
{

  // Methods
  public static string parseFromDate(DateTime dateTime, string datePattern);
  public static string parseFromDate(DateTime dateTime, string datePattern, IFormatProvider formatProvider);
  public static DateTime parseToDate(string dateString, string datePattern);
}
```

# NeitherTypeNorTypeIdIsSpecifiedException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → NeitherTypeNorTypeIdIsSpecifiedException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class NeitherTypeNorTypeIdIsSpecifiedException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public NeitherTypeNorTypeIdIsSpecifiedException();
  public NeitherTypeNorTypeIdIsSpecifiedException(string message);
  public NeitherTypeNorTypeIdIsSpecifiedException(string message, Exception innerException);
}
```

# OnAddEventArgs Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnAddEventArgs

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

```cs
public class OnAddEventArgs
{

  // Methods
  public void BaseAddItem();
  public void BaseAddItem(bool ignorePermissions);
}
```

# OnAfterAddEventArgs Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnAfterAddEventArgs

```cs
public class OnAfterAddEventArgs
{

  // Properties
  public string Id { get; }
  public IEnumerable<String> IdList { get; }
  public string TypeId { get; }
}
```

# OnAfterCopyEventArgs Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnAfterCopyEventArgs

```cs
public class OnAfterCopyEventArgs
{

  // Properties
  public Dictionary<String, CopiedItemInfo> CopyResults { get; }
}
```

# OnAfterDeleteEventArgs Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnAfterDeleteEventArgs

```cs
public class OnAfterDeleteEventArgs
{

  // Properties
  public string Id { get; }
  public IEnumerable<String> IdList { get; }
}
```

# OnAfterPromoteEventArgs Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnAfterPromoteEventArgs

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

```cs
public class OnAfterPromoteEventArgs
{

  // Properties
  public IDictionary<String, LifeCycleTransitionInfo> ItemTransitions { get; }
}
```

# OnAfterResetLifecycleEventArgs Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnAfterResetLifecycleEventArgs

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

```cs
public class OnAfterResetLifecycleEventArgs
{

  // Properties
  public IDictionary<String, ResetDefaultLifecycleInfo> ItemResetInfoDict { get; }
  public LifecycleResetType LifecycleResetType { get; }
}
```

# OnAfterSyncAddEventArgs Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnAfterSyncAddEventArgs

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

```cs
public class OnAfterSyncAddEventArgs
{

  // Properties
  public string Id { get; }
  public IEnumerable<String> IdList { get; }
  public string TypeId { get; }
}
```

# OnAfterSyncUpdateEventArgs Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnAfterSyncUpdateEventArgs

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

```cs
public class OnAfterSyncUpdateEventArgs
{

  // Properties
  public string Id { get; }
  public IEnumerable<String> IdList { get; }
  public string TypeId { get; }
}
```

# OnAfterUpdateEventArgs Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnAfterUpdateEventArgs

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

```cs
public class OnAfterUpdateEventArgs
{

  // Properties
  public string Id { get; }
}
```

# OnBeforeDeleteEventArgs Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnBeforeDeleteEventArgs

```cs
public class OnBeforeDeleteEventArgs
{

  // Properties
  public string Id { get; }
  public IEnumerable<String> IdList { get; }
}
```

# OnBeforePromoteEventArgs Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnBeforePromoteEventArgs

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

```cs
public class OnBeforePromoteEventArgs
{

  // Properties
  public IDictionary<String, LifeCycleTransitionInfo> ItemTransitions { get; }
}
```

# OnBeforeSyncUpdateEventArgs Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnBeforeSyncUpdateEventArgs

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

```cs
public class OnBeforeSyncUpdateEventArgs
{

  // Properties
  public string Id { get; }
  public IEnumerable<String> IdList { get; }
  public string TypeId { get; }
}
```

# OnBeforeUpdateEventArgs Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnBeforeUpdateEventArgs

```cs
public class OnBeforeUpdateEventArgs
{

  // Properties
  public string Id { get; }
  public IEnumerable<String> IdList { get; }
}
```

# OnDeleteEventArgs Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnDeleteEventArgs

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

```cs
public class OnDeleteEventArgs
{

  // Methods
  public void BaseDeleteItem(XmlDocument outDom);
  public void BaseDeleteItem(XmlDocument outDom, bool forceIgnorePermissions);
}
```

# OnGetEventArgs Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnGetEventArgs

```cs
public class OnGetEventArgs
{

  // Properties
  public bool ForceIgnorePermissions { get; }
  public bool TemporaryFlagForIR058161PreventsExceptionThrownFromGetItem { get; set; }

  // Methods
  public void BaseGetItem(XmlDocument outDom);
  public void BaseGetItem(XmlDocument outDom, bool forceIgnorePermissions);
}
```

# OnPromoteEventArgs Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnPromoteEventArgs

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

```cs
public class OnPromoteEventArgs
{

  // Properties
  public string ToStateName { get; }

  // Methods
  public void BasePromoteItem();
}
```

# OnUpdateEventArgs Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnUpdateEventArgs

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

```cs
public class OnUpdateEventArgs
{

  // Methods
  public void BaseUpdateItem(XmlDocument responseDom);
  public void BaseUpdateItem(XmlDocument responseDom, bool forceIgnorePermissions);
}
```

# PasswordExpiredException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → InnovatorServerAuthenticationException → PasswordExpiredException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class PasswordExpiredException : Aras.Server.Core.InnovatorServerAuthenticationException
{
  // Constructors
  public PasswordExpiredException();
  public PasswordExpiredException(string message);
  public PasswordExpiredException(string message, Exception innerException);

  // Methods
  public void GetObjectData(SerializationInfo info, StreamingContext context);
  public void ToSoapFault(XmlDocument faultDom);
}
```

# PatternMismatchException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → PatternMismatchException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class PatternMismatchException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public PatternMismatchException();
  public PatternMismatchException(string message);
  public PatternMismatchException(string message, Exception innerException);
}
```

# Permissions Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → Permissions

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

```cs
public class Permissions : Aras.Server.Core.CCProxy
{

  // Methods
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
}
```

# PermissionsException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → AuthenticationBrokerValidationException → PermissionsException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class PermissionsException : Aras.Server.Core.AuthenticationBrokerValidationException
{
  // Constructors
  public PermissionsException();
  public PermissionsException(string message);
  public PermissionsException(string message, Exception exception);

  // Properties
  public string Message { get; }
}
```

# PermissionsNoCanAddFoundException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → PermissionsNoCanAddFoundException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class PermissionsNoCanAddFoundException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public PermissionsNoCanAddFoundException();
  public PermissionsNoCanAddFoundException(string message);
  public PermissionsNoCanAddFoundException(string message, Exception innerException);
}
```

# PropertiesAreNotUniqueException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → PropertiesAreNotUniqueException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class PropertiesAreNotUniqueException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public PropertiesAreNotUniqueException();
  public PropertiesAreNotUniqueException(string message);
  public PropertiesAreNotUniqueException(string message, Exception innerException);
}
```

# PropertyValidator Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → PropertyValidator

```cs
public class PropertyValidator
{

  // Properties
  public Regex PropertyNameValidationByReservedWordsRegex { get; }
}
```

# PropertyValue4ClassificationIsInvalidException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → PropertyValue4ClassificationIsInvalidException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class PropertyValue4ClassificationIsInvalidException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public PropertyValue4ClassificationIsInvalidException();
  public PropertyValue4ClassificationIsInvalidException(string message);
  public PropertyValue4ClassificationIsInvalidException(string message, Exception innerException);
}
```

# PropertyValueFormatException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → PropertyValueFormatException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class PropertyValueFormatException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public PropertyValueFormatException();
  public PropertyValueFormatException(string message);
  public PropertyValueFormatException(string message, Exception innerException);
}
```

# PropertyValueOverflowException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → PropertyValueOverflowException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class PropertyValueOverflowException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public PropertyValueOverflowException();
  public PropertyValueOverflowException(string message);
  public PropertyValueOverflowException(string message, Exception innerException);
}
```

# RelationshipTypeNotFoundException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → RelationshipTypeNotFoundException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class RelationshipTypeNotFoundException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public RelationshipTypeNotFoundException();
  public RelationshipTypeNotFoundException(string faultMessage);
  public RelationshipTypeNotFoundException(string message, Exception innerException);
}
```

# ReplicationException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ReplicationException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class ReplicationException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public ReplicationException();
  public ReplicationException(string faultMessage);
  public ReplicationException(string message, Exception innerException);
}
```

# ResetDefaultLifecycleInfo Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ResetDefaultLifecycleInfo

```cs
public class ResetDefaultLifecycleInfo
{
  // Constructors
  public ResetDefaultLifecycleInfo();

  // Properties
  public string NewLifecycleId { get; set; }
  public string NewLifecycleStateId { get; set; }
  public string OldLifecycleId { get; set; }
  public string OldLifecycleStateId { get; set; }
}
```

# RevisionValueNotFoundException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → RevisionValueNotFoundException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class RevisionValueNotFoundException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public RevisionValueNotFoundException();
  public RevisionValueNotFoundException(string faultMessage);
  public RevisionValueNotFoundException(string message, Exception innerException);
}
```

# ServerConfigException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → ServerConfigException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class ServerConfigException : System.Exception
{
  // Constructors
  public ServerConfigException();
  public ServerConfigException(string message);
  public ServerConfigException(string message, Exception innerException);
}
```

# ServerEnvironment Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ServerEnvironment

```cs
public class ServerEnvironment
{

  // Methods
  public string GetTempFolderPath();
  public string TransformUrl(string inputUrl, bool forServer);
  public string TransformUrl(string inputUrl, NameValueCollection table, bool forServer);
}
```

# ServerLocaleCannotBeDetectedException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ServerLocaleCannotBeDetectedException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class ServerLocaleCannotBeDetectedException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public ServerLocaleCannotBeDetectedException();
  public ServerLocaleCannotBeDetectedException(string faultMessage);
  public ServerLocaleCannotBeDetectedException(string message, Exception innerException);
}
```

# SPHttpHandler Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → SPHttpHandler

Implements [IDisposable](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable), [IHttpHandler](https://docs.microsoft.com/en-us/dotnet/api/system.web.ihttphandler)

```cs
public class SPHttpHandler : System.IDisposable, System.Web.IHttpHandler
{
  // Constructors
  public SPHttpHandler();

  // Properties
  public bool IsReusable { get; }

  // Methods
  public void Dispose();
  public ICredentials GetDedicatedUserCredentials();
  public void ProcessRequest(HttpContext context);
}
```

# Startup Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → Startup

```cs
public class Startup : Aras.Server.Core.CCProxy
{

  // Methods
  public void debuglog(string reason, object msg);
  public void InnovatorServerMain();
}
```

# StructureBrowser Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → StructureBrowser

```cs
public class StructureBrowser : Aras.Server.Core.CCProxy
{
  // Constructors
  public StructureBrowser(ref CallContext callContext);

  // Fields
  public Dictionary<String, String[]> itemPropertiesToSelect;
  public Dictionary<String, String[]> itemTypeRelshipsToSelect;
  public Dictionary<String, String[]> polyItemSourcesToSelect;
  public Dictionary<String, String[]> relshipPropertiesToSelect;

  // Properties
  public string differentColor { get; set; }
  public string differentRevisionsColor { get; set; }
  public string equalColor { get; set; }

  // Methods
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
}
```

# StructureItem Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → StructureItem

Attributes [XmlRootAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.xml.serialization.xmlrootattribute), [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class StructureItem
{
  // Constructors
  public StructureItem();
  public StructureItem(InnovatorDataSet rs);
  public StructureItem(string id, InnovatorDataSet rs);

  // Properties
  public string ColorsDifferent { get; set; }
  public string ColorsDifferentRevisions { get; set; }
  public string ColorsEqual { get; set; }
  public string Config_id { get; set; }
  public string ConfigId { get; set; }
  public StructureItem FirstNode { get; }
  public string Generation { get; set; }
  public StructureItem i_child { get; }
  public StructureItem i_last_child { get; }
  public StructureItem i_next { get; }
  public StructureItem i_parent { get; }
  public StructureItem i_prev { get; }
  public string Icon { get; set; }
  public string Id { get; set; }
  public int Index { get; }
  public string this[string key] { get; set; }
  public string ItemTypeLabel { get; set; }
  public string ItemTypeName { get; set; }
  public string Keyed_name { get; set; }
  public string KeyedName { get; set; }
  public StructureItem LastNode { get; }
  public bool Loaded { get; set; }
  public string Major_rev { get; set; }
  public string MajorRev { get; set; }
  public StructureItem NextNode { get; }
  public StructureItemCollection Nodes { get; }
  public StructureItem Parent { get; }
  public StructureItem PrevNode { get; }
  public string RelationshipTypeName { get; set; }
  public string Source_id { get; set; }
  public string SourceId { get; set; }
  public string Text_color { get; set; }
  public string TextColor { get; set; }

  // Methods
  public StructureItem AddChildItem(StructureItem node);
  public object Clone();
  public int CompareTo(StructureItem other);
  public void CompareTo(StructureItem other, bool withChildItems);
  public int GetItemCount(bool includeSubtrees);
  public string ToString();
  public string ToString(bool includeSubtrees);
}
```

# StructureItemCollection Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → StructureItemCollection

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class StructureItemCollection
{

  // Properties
  public int Count { get; }
  public StructureItem this[int index] { get; }

  // Methods
  public int Add(StructureItem node);
  public void AddRange(StructureItem[] nodes);
}
```

# SuccessfulLoginEventArgs Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → SuccessfulLoginEventArgs

```cs
public class SuccessfulLoginEventArgs
{

  // Properties
  public string LoginName { get; }
}
```

# SystemEventLogger Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → SystemEventLogger

```cs
public class SystemEventLogger
{

  // Methods
  public void CreateSystemLogRecord(string eventType, string methodName, string loginName, string comment);
}
```

# TagIsNotFoundInRequestException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → TagIsNotFoundInRequestException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class TagIsNotFoundInRequestException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public TagIsNotFoundInRequestException();
  public TagIsNotFoundInRequestException(string faultMessage);
  public TagIsNotFoundInRequestException(string message, Exception innerException);
}
```

# TagItemIsNotFoundInRequestException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → TagItemIsNotFoundInRequestException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class TagItemIsNotFoundInRequestException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public TagItemIsNotFoundInRequestException();
  public TagItemIsNotFoundInRequestException(string faultMessage);
  public TagItemIsNotFoundInRequestException(string message, Exception innerException);
}
```

# TagItemIsNotFoundInResponseException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → TagItemIsNotFoundInResponseException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class TagItemIsNotFoundInResponseException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public TagItemIsNotFoundInResponseException();
  public TagItemIsNotFoundInResponseException(string faultMessage);
  public TagItemIsNotFoundInResponseException(string message, Exception innerException);
}
```

# Tasks Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → Tasks

```cs
public class Tasks : Aras.Server.Core.CCProxy
{
}
```

# TokenTimeoutException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → AuthenticationBrokerValidationException → TokenTimeoutException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class TokenTimeoutException : Aras.Server.Core.AuthenticationBrokerValidationException
{
  // Constructors
  public TokenTimeoutException();
  public TokenTimeoutException(string message);
  public TokenTimeoutException(string message, Exception exception);

  // Properties
  public string Message { get; }
}
```

# Transaction Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → Transaction

```cs
public class Transaction : Aras.Server.Core.CCProxy
{

  // Methods
  public void TransactionExecutePostMethods();
  public void TransactionSendPromoteEmails();
  public void TransactionSendWorkflowEmails();
}
```

# Transformation Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → Transformation

```cs
public class Transformation : Aras.Server.Core.CCProxy
{

  // Methods
  public string Substitution(string body, bool doEscape4Xml, string matchName, XmlElement xmlDom);
  public string SubstitutionStage1(ref string body);
}
```

# UpdateCheckSettings Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → UpdateCheckSettings

```cs
public class UpdateCheckSettings
{
  // Constructors
  public UpdateCheckSettings();

  // Properties
  public int Interval { get; }
}
```

# UpdateItemProxy Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → UpdateItemProxy

```cs
public class UpdateItemProxy : Aras.Server.Core.CCProxy
{

  // Methods
  public void UpdateItem(XmlDocument itemDom, XmlDocument responseDom);
}
```

# UserInfo Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → UserInfo

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

Implements ICacheable

```cs
public class UserInfo : Aras.IOME.ICacheable
{

  // Properties
  public string Id { get; }
  public string LoginName { get; }
  public bool LogOnEnabled { get; }

  // Methods
  public string[] GetGuidsItemDependsOn();
}
```

# Utilities Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → Utilities

```cs
public class Utilities : Aras.Server.Core.CCProxy
{

  // Methods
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
}
```

# Variables Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → Variables

```cs
public class Variables : Aras.Server.Core.CCProxy
{

  // Fields
  public const string CountLicensesVarId = @"240291675754464CB9E0288C17D8A02B";
  public const string CreatePrivateKeyVarId = @"83DECDA1E04E4505B28B17658AD1D934";

  // Properties
  public InnovatorDatabase InnDatabase { get; }

  // Methods
  public int GetActiveUsersCount(IInnovatorDatabase innovatorDatabase);
  public string GetAuthUserID();
  public string GetFrameworkLicenseKey();
  public LicenseType GetLicenseType();
  public string GetLoginName();
  public string GetServerLocale(bool isCaching);
  public string GetServerName();
  public string GetUserID();
  public string GetUserIPAddr();
}
```

# VersionInfoContentException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → VersionInfoContentException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class VersionInfoContentException : Aras.Server.Core.InnovatorServerException
{
  // Constructors
  public VersionInfoContentException();
  public VersionInfoContentException(string faultMessage);
  public VersionInfoContentException(string message, Exception innerException);
}
```

# Workflow Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → Workflow

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

```cs
public class Workflow : Aras.Server.Core.CCProxy
{

  // Methods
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
}
```

# WrongCacheRegistrationException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → WrongCacheRegistrationException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class WrongCacheRegistrationException : System.Exception
{
  // Constructors
  public WrongCacheRegistrationException();
  public WrongCacheRegistrationException(string message);
  public WrongCacheRegistrationException(string message, Exception ex);
}
```

# WrongTokenFormatException Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → AuthenticationBrokerValidationException → WrongTokenFormatException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

```cs
public class WrongTokenFormatException : Aras.Server.Core.AuthenticationBrokerValidationException
{
  // Constructors
  public WrongTokenFormatException();
  public WrongTokenFormatException(string message);
  public WrongTokenFormatException(string message, Exception exception);

  // Properties
  public string Message { get; }
}
```

# XML Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → XML

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

```cs
public class XML : Aras.Server.Core.CCProxy
{

  // Methods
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
}
```

# XmlProxy Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → XML → XmlProxy

```cs
public class XmlProxy : Aras.Server.Core.XML
{

  // Methods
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
}
```
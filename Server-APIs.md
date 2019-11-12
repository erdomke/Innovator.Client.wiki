# Aras.Common.Compression

## CompressionType Enum

- Namespace: Aras.Common.Compression
- Assemblies: Aras.Server.Core

```cs
public enum CompressionType
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum) → CompressionType

### Fields

```cs
{
  gzip = 0,
  deflate = 1,
  none = 2,
}
```

# Aras.Common.Service

## UpdateInfo Class

- Namespace: Aras.Common.Service
- Assemblies: Aras.Server.Core

```cs
public class UpdateInfo
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → UpdateInfo

Attributes [XmlTypeAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.xml.serialization.xmltypeattribute), [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public UpdateInfo();
```

### Properties

```cs
public string content { get; set; };
public string signature { get; set; };
```

# Aras.ConversionFramework.ConversionServer.Configuration

## ConversionServerConfigurationSection Class

- Namespace: Aras.ConversionFramework.ConversionServer.Configuration
- Assemblies: Conversion.Base

```cs
public class ConversionServerConfigurationSection : System.Configuration.ConfigurationSection
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ConfigurationElement](https://docs.microsoft.com/en-us/dotnet/api/system.configuration.configurationelement) → [ConfigurationSection](https://docs.microsoft.com/en-us/dotnet/api/system.configuration.configurationsection) → ConversionServerConfigurationSection

### Constructors

```cs
public ConversionServerConfigurationSection();
```

### Properties

```cs
public ConverterElementCollection Converters { get; };
public InnovatorServerElement InnovatorServer { get; set; };
```

## ConverterElement Class

- Namespace: Aras.ConversionFramework.ConversionServer.Configuration
- Assemblies: Conversion.Base

```cs
public class ConverterElement : System.Configuration.ConfigurationElement
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ConfigurationElement](https://docs.microsoft.com/en-us/dotnet/api/system.configuration.configurationelement) → ConverterElement

### Constructors

```cs
public ConverterElement();
```

### Properties

```cs
public string Name { get; set; };
public string Type { get; set; };
```

## ConverterElementCollection Class

- Namespace: Aras.ConversionFramework.ConversionServer.Configuration
- Assemblies: Conversion.Base

```cs
public class ConverterElementCollection : System.Configuration.ConfigurationElementCollection, System.Collections.Generic.IEnumerable<ConverterElement>
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ConfigurationElement](https://docs.microsoft.com/en-us/dotnet/api/system.configuration.configurationelement) → [ConfigurationElementCollection](https://docs.microsoft.com/en-us/dotnet/api/system.configuration.configurationelementcollection) → ConverterElementCollection

Attributes [ConfigurationCollectionAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.configuration.configurationcollectionattribute)

Implements [IEnumerable\<ConverterElement>](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)

### Constructors

```cs
public ConverterElementCollection();
```

### Methods

```cs
public IEnumerator<ConverterElement> GetEnumerator();
```

## InnovatorServerElement Class

- Namespace: Aras.ConversionFramework.ConversionServer.Configuration
- Assemblies: Conversion.Base

```cs
public class InnovatorServerElement : System.Configuration.ConfigurationElement
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ConfigurationElement](https://docs.microsoft.com/en-us/dotnet/api/system.configuration.configurationelement) → InnovatorServerElement

### Constructors

```cs
public InnovatorServerElement();
```

### Properties

```cs
public Uri Url { get; set; };
```

## TempFolderElement Class

- Namespace: Aras.ConversionFramework.ConversionServer.Configuration
- Assemblies: Conversion.Base

```cs
public class TempFolderElement : System.Configuration.ConfigurationElement
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ConfigurationElement](https://docs.microsoft.com/en-us/dotnet/api/system.configuration.configurationelement) → TempFolderElement

### Constructors

```cs
public TempFolderElement();
```

### Properties

```cs
public string Path { get; set; };
```

# Aras.ConversionFramework.Converter

## ConversionConfigurationManager Class

- Namespace: Aras.ConversionFramework.Converter
- Assemblies: Conversion.Base

```cs
public class ConversionConfigurationManager
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ConversionConfigurationManager

### Methods

```cs
public Configuration GetConverterConfiguration();
public static ConversionConfigurationManager GetInstance();
```

## ConversionContext Class

- Namespace: Aras.ConversionFramework.Converter
- Assemblies: Conversion.Base

```cs
public class ConversionContext
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ConversionContext

### Constructors

```cs
public ConversionContext(IServerConnection connection, IConversionTask conversionTask, string conversionTempFolder);
```

### Properties

```cs
public IServerConnection Connection { get; };
public IConversionTask ConversionTask { get; };
public string ConversionTempFolder { get; };
```

## FileConversionResult Class

- Namespace: Aras.ConversionFramework.Converter
- Assemblies: Conversion.Base

```cs
public class FileConversionResult
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → FileConversionResult

### Constructors

```cs
public FileConversionResult();
public FileConversionResult(string fileID, string kind);
```

### Properties

```cs
public string FileID { get; set; };
public string Kind { get; set; };
```

## IConversionTask Interface

- Namespace: Aras.ConversionFramework.Converter
- Assemblies: Conversion.Base

```cs
public interface IConversionTask
```

### Properties

```cs
public string FileID { get; };
public string UserData { get; };
```

## IConverter Interface

- Namespace: Aras.ConversionFramework.Converter
- Assemblies: Conversion.Base

```cs
public interface IConverter : System.IDisposable
```

Implements [IDisposable](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable)

### Methods

```cs
public IList<FileConversionResult> Convert(ConversionContext context);
```

## VaultFileConverter Class

- Namespace: Aras.ConversionFramework.Converter
- Assemblies: Conversion.Base

```cs
public abstract class VaultFileConverter : Aras.ConversionFramework.Converter.IConverter
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → VaultFileConverter

Implements IConverter

### Methods

```cs
public IList<FileConversionResult> Convert(ConversionContext context);
public void Dispose();
```

# Aras.ConversionFramework.Exceptions

## ItemErrorException Class

- Namespace: Aras.ConversionFramework.Exceptions
- Assemblies: Conversion.Base

```cs
public class ItemErrorException : System.Exception
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → ItemErrorException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public ItemErrorException();
public ItemErrorException(Item error);
public ItemErrorException(string message);
public ItemErrorException(string message, Exception ex);
```

### Properties

```cs
public Item Error { get; };
```

### Methods

```cs
public void GetObjectData(SerializationInfo info, StreamingContext context);
```

# Aras.ConversionFramework.Utilities

## VaultManager Class

- Namespace: Aras.ConversionFramework.Utilities
- Assemblies: Conversion.Base

```cs
public class VaultManager : System.IDisposable
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → VaultManager

Implements [IDisposable](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable)

### Constructors

```cs
public VaultManager(IServerConnection serverConnection, string tempFolder);
```

### Methods

```cs
public void Dispose();
public IDictionary<String, FileInfo> DownloadFiles(IList<String> fileIds);
public IDictionary<FileInfo, String> UploadFiles(IList<FileInfo> listOfFileForUpload);
```

# Aras.IOME

## Evaluator Class

- Namespace: Aras.IOME
- Assemblies: Aras.Server.Core

```cs
public class Evaluator
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → Evaluator

### Constructors

```cs
public Evaluator(CallContext callContext);
```

### Methods

```cs
public Type DoCompile(string methodId);
public XmlDocument get_method_config();
public XmlDocument GetMethodConfig();
```

# Aras.Server

## License Class

- Namespace: Aras.Server
- Assemblies: Aras.Server.Core

```cs
public abstract class License
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → License

### Fields

```cs
public const string ArasCorpIssuer = @"Aras Corp";
public const string BatchLoader = @"BatchLoader";
public const string SecureKey = @"sdfli389thkfgh";
```

### Methods

```cs
public static StringCollection GetMacAddresses();
public static string Validate(string license);
public static bool Validate(LicenseArgs licenseArguments, string keyToCheck);
public static string ValidateAddOn(string keyToCheck, string tool, string version);
```

## LicenseArgs Class

- Namespace: Aras.Server
- Assemblies: Aras.Server.Core

```cs
public class LicenseArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → LicenseArgs

### Constructors

```cs
public LicenseArgs();
```

### Properties

```cs
public string CompanyName { get; set; };
public string Count { get; set; };
public string ExpirationDate { get; set; };
public string LicenseType { get; set; };
public string MacAddress { get; set; };
public string Salt { get; set; };
public int Version { get; set; };
```

# Aras.Server.Configuration

## FeatureTreeConfigurationSection Class

- Namespace: Aras.Server.Configuration
- Assemblies: Aras.Server.Core

```cs
public class FeatureTreeConfigurationSection : System.Configuration.ConfigurationSection
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ConfigurationElement](https://docs.microsoft.com/en-us/dotnet/api/system.configuration.configurationelement) → [ConfigurationSection](https://docs.microsoft.com/en-us/dotnet/api/system.configuration.configurationsection) → FeatureTreeConfigurationSection

### Constructors

```cs
public FeatureTreeConfigurationSection();
```

### Properties

```cs
public int UpdatePeriodDays { get; set; };
```

# Aras.Server.Core

## ActivityIsClonedAlreadyException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ActivityIsClonedAlreadyException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ActivityIsClonedAlreadyException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public ActivityIsClonedAlreadyException();
public ActivityIsClonedAlreadyException(string faultMessage);
public ActivityIsClonedAlreadyException(string message, Exception exception);
```

## AddItemProxy Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class AddItemProxy : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → AddItemProxy

### Methods

```cs
public void AddItem(ref XmlDocument itemDom, ref XmlDocument responseDom);
```

## AfterVersionEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class AfterVersionEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → AfterVersionEventArgs

### Properties

```cs
public string NewItemId { get; };
```

## AlreadyLoggedInException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class AlreadyLoggedInException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → AlreadyLoggedInException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public AlreadyLoggedInException();
public AlreadyLoggedInException(string message);
public AlreadyLoggedInException(string message, Exception exception);
```

## AmbiguousCriteriaException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class AmbiguousCriteriaException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → AmbiguousCriteriaException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public AmbiguousCriteriaException();
public AmbiguousCriteriaException(string faultMessage);
public AmbiguousCriteriaException(string message, Exception innerException);
```

## ApplyItemProxy Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ApplyItemProxy : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → ApplyItemProxy

### Properties

```cs
public InnovatorDatabase InnDatabase { get; };
```

### Methods

```cs
public void ApplyItem(ref XmlDocument inDom, ref XmlDocument outDom);
public void ApplyMethod(ref XmlDocument inDom, ref XmlDocument outDom);
public void ApplySQL(ref XmlDocument inDom, ref XmlDocument passedOutDom);
public void EditItem(XmlDocument itemDom, XmlDocument responseDom);
public bool ExecuteMethodByName(ref XmlDocument inDom, ref XmlDocument outDom, ref string methodName);
public bool ExecuteMethodByName(ref XmlDocument inDom, ref XmlDocument outDom, ref string methodName, ref bool mustBeCalled);
```

## AttributeIdIsMissingException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class AttributeIdIsMissingException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → AttributeIdIsMissingException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public AttributeIdIsMissingException();
public AttributeIdIsMissingException(string faultMessage);
public AttributeIdIsMissingException(string message, Exception innerException);
```

## AuthenticationBrokerValidationException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class AuthenticationBrokerValidationException : System.Exception
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → AuthenticationBrokerValidationException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public AuthenticationBrokerValidationException();
public AuthenticationBrokerValidationException(string message);
public AuthenticationBrokerValidationException(string message, Exception exception);
```

## BaseHttpHandler Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class BaseHttpHandler : System.Web.UI.Page
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Control](https://docs.microsoft.com/en-us/dotnet/api/system.web.ui.control) → [TemplateControl](https://docs.microsoft.com/en-us/dotnet/api/system.web.ui.templatecontrol) → [Page](https://docs.microsoft.com/en-us/dotnet/api/system.web.ui.page) → BaseHttpHandler

### Constructors

```cs
public BaseHttpHandler();
```

## CacheMethodInfo Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class CacheMethodInfo : Aras.IOME.ICacheable
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CacheMethodInfo

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

Implements ICacheable

### Methods

```cs
public string[] GetGuidsItemDependsOn();
```

## CacheSegmentType Enum

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public enum CacheSegmentType
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum) → CacheSegmentType

### Fields

```cs
{
  Metadata = 0,
  Application = 1,
}
```

## CallContext Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class CallContext : System.IDisposable
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CallContext

Implements [IDisposable](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable)

### Constructors

```cs
public CallContext(HttpApplication application);
public CallContext(HttpContext context);
```

### Properties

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

### Methods

```cs
public void Dispose();
```

## CCProxy Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy

### Properties

```cs
public CallContext CCO { get; };
public InnovatorDatabase InnDatabase { get; };
```

### Methods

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

## ClassificationCannotBeChangedException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ClassificationCannotBeChangedException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ClassificationCannotBeChangedException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public ClassificationCannotBeChangedException();
public ClassificationCannotBeChangedException(string message);
public ClassificationCannotBeChangedException(string message, Exception exception);
```

## ClientLogOnPolicy Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ClientLogOnPolicy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ClientLogOnPolicy

### Constructors

```cs
public ClientLogOnPolicy(string allowedDomainNamesPattern, string allowedDomainUsersPattern, string deniedDomainUsersPattern);
```

### Properties

```cs
public string AllowedDomainNamesPattern { get; };
public string AllowedDomainUsersPattern { get; };
public string DeniedDomainUsersPattern { get; };
```

## ClientMethodInfo Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ClientMethodInfo : Aras.IOME.ICacheable
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ClientMethodInfo

Implements ICacheable

### Properties

```cs
public string Id { get; };
public string MethodCode { get; };
public string MethodType { get; };
public string Name { get; };
```

### Methods

```cs
public string[] GetGuidsItemDependsOn();
```

## CopiedItemInfo Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class CopiedItemInfo : System.IEquatable<CopiedItemInfo>
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CopiedItemInfo

Implements [IEquatable\<CopiedItemInfo>](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1)

### Properties

```cs
public string ItemTypeName { get; };
public string NewId { get; };
```

### Methods

```cs
public bool Equals(CopiedItemInfo other);
```

## CryptographicException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class CryptographicException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → CryptographicException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public CryptographicException();
public CryptographicException(string faultMessage);
public CryptographicException(string message, Exception exception);
```

## CurrentStateIsNullException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class CurrentStateIsNullException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → CurrentStateIsNullException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public CurrentStateIsNullException();
public CurrentStateIsNullException(string faultMessage);
public CurrentStateIsNullException(string message, Exception exception);
```

## DB Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class DB : Aras.Server.Core.CCProxy, System.IDisposable
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → DB

Implements [IDisposable](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable)

### Properties

```cs
public Dictionary<InnovatorDatabase, Int32> ActiveDatabases { get; };
public string DatabaseConnectType { get; set; };
public string DatabaseName { get; };
public InnovatorDatabase InnDatabase { get; set; };
```

### Methods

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

## DBPrimaryKeyConstraintViolationException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class DBPrimaryKeyConstraintViolationException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → DBPrimaryKeyConstraintViolationException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public DBPrimaryKeyConstraintViolationException();
public DBPrimaryKeyConstraintViolationException(string message);
public DBPrimaryKeyConstraintViolationException(string message, Exception exception);
```

## DBUniqueConstraintViolationException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class DBUniqueConstraintViolationException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → DBUniqueConstraintViolationException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public DBUniqueConstraintViolationException();
public DBUniqueConstraintViolationException(string message);
public DBUniqueConstraintViolationException(string message, Exception exception);
```

## DBUniqueIndexViolationException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class DBUniqueIndexViolationException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → DBUniqueIndexViolationException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public DBUniqueIndexViolationException();
public DBUniqueIndexViolationException(string message);
public DBUniqueIndexViolationException(string message, Exception exception);
```

## Email Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class Email : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → Email

### Methods

```cs
public void SendEmailEx(ref XmlElement item, ref XmlElement emailElem, string identityName, ref XmlDocument responseDom);
public void SendEmailExternal(ref XmlDocument itemDom, ref XmlDocument responseDom);
public void SendEmailToIdentity(ref string toIdentity, ref string subject, ref string body, ref string fromUser);
public void SendEmailToIdentityEx(ref string toIdentity, ref string subject, ref string plainBody, ref string htmlBody, ref string fromUser);
public void setup_smtpmail_server_and_send(MailMessage msg);
public void SetupSmtpMailServerAndSend(MailMessage msg);
```

## ErrorLookup Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ErrorLookup : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → ErrorLookup

### Methods

```cs
public string Lookup(string name);
public string Lookup(string name, string par1);
public string Lookup(string name, object[] parameters);
public string Lookup(string name, string par1, string par2);
public string Lookup(string name, object par1, string par2, string par3);
```

## ExportImport Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ExportImport : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → ExportImport

### Methods

```cs
public void AddFileToRename(string fileId, string newFileName, XmlDocument resultDom);
public void CopyItem(ref XmlDocument inDom, ref XmlDocument outDom);
public void CopyItem2(ref XmlDocument itemDom, ref XmlDocument responseDom);
public void CopyItem2Internal(XmlDocument itemDom, XmlDocument responseDom);
public void CopyItemEx(ref XmlDocument itemDom, ref XmlDocument passedResponseDom);
public void RenamePhysicalFiles(XmlDocument outDom);
public void RestoreRenamedFiles(XmlDocument outDom);
```

## FailedLoginEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class FailedLoginEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → FailedLoginEventArgs

### Properties

```cs
public string LoginName { get; };
```

## FeatureTreeInfo Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class FeatureTreeInfo
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → FeatureTreeInfo

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public FeatureTreeInfo();
```

### Fields

```cs
public Nullable<DateTime> modified_on;
```

## GetItemGrid Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class GetItemGrid : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → GetItemGrid

### Methods

```cs
public void PopulateRelationshipsTables(XmlDocument inDom, XmlDocument outDom);
```

## GetItemProxy Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class GetItemProxy : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → GetItemProxy

### Methods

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

## GuidModule Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class GuidModule
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → GuidModule

### Methods

```cs
public static bool IsIdValid(string itemId, bool doThrowException);
```

## ICachePublicAPI Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface ICachePublicAPI
```

### Methods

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

## IContextState Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IContextState
```

### Properties

```cs
public int Count { get; };
public object this[object key] { get; set; };
```

### Methods

```cs
public void Add(object key, object value);
public void Clear();
public bool Contains(object key);
public void Remove(object key);
```

## IdentityInfo Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class IdentityInfo
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → IdentityInfo

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Properties

```cs
public string Id { get; };
public string Name { get; };
```

## IExceptionDetail Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IExceptionDetail
```

### Properties

```cs
public string GetNameOfDetail { get; };
```

### Methods

```cs
public IXPathNavigable ToXmlElement(IXPathNavigable faultDom);
```

## IHttpSessionStateManager Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IHttpSessionStateManager
```

### Methods

```cs
public void AquireExclusiveLock();
```

## IIdentityModule Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IIdentityModule
```

### Methods

```cs
public string GetIdentityIdByName(string name);
public string GetIdentityIdByUserId(string userId);
public string GetIdentityNameByIdentityId(string identityId);
public string GetIdentityNameByUserId(string userId);
public string GetSystemIdentity(string systemIdentityName, XmlElement item);
public string GetUserAliases(string userId);
```

## IInnovatorDatabase Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IInnovatorDatabase
```

### Properties

```cs
public int CommandTimeout { get; set; };
public ConnectionState ConnectionState { get; };
public string DatabaseServerName { get; };
public string EngineEdition { get; };
public bool HasActiveTransaction { get; };
```

### Methods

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

## IInnovatorDatabaseCommonInteractions Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IInnovatorDatabaseCommonInteractions : System.IDisposable
```

Implements [IDisposable](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable)

### Properties

```cs
public ConnectionState ConnectionState { get; };
public SqlConnection CurrentConnection { get; };
public SqlTransaction CurrentTransaction { get; };
public bool HasActiveTransaction { get; };
```

### Methods

```cs
public void BeginTransaction();
public void BeginTransaction(IsolationLevel isolationLevel);
public void CloseConnection();
public void CommitTransaction();
public void OpenConnection();
public void RollbackAndClose();
public void RollbackTransaction();
```

## IInnovatorServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IInnovatorServerMethod
```

### Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, XmlDocument outDom);
```

## ILocker Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface ILocker
```

### Methods

```cs
public void ReleaseLock(object lockObject);
public object TryGetLock(string key, ref bool lockTaken);
```

## IncompatiblePasswordHashAlgorithmException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class IncompatiblePasswordHashAlgorithmException : Aras.Server.Core.InnovatorServerAuthenticationException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → InnovatorServerAuthenticationException → IncompatiblePasswordHashAlgorithmException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public IncompatiblePasswordHashAlgorithmException();
public IncompatiblePasswordHashAlgorithmException(string message);
public IncompatiblePasswordHashAlgorithmException(string message, Exception exception);
```

### Methods

```cs
public void ToSoapFault(XmlDocument faultDom);
```

## IncorrectFileIdException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class IncorrectFileIdException : Aras.Server.Core.AuthenticationBrokerValidationException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → AuthenticationBrokerValidationException → IncorrectFileIdException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public IncorrectFileIdException();
public IncorrectFileIdException(string message);
public IncorrectFileIdException(string message, Exception exception);
```

### Properties

```cs
public string Message { get; };
```

## InnovatorApplication Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public abstract class InnovatorApplication
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → InnovatorApplication

### Methods

```cs
public static XmlDocument ServerInfoXmlDom(CallContext callContext);
```

## InnovatorDatabase Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public abstract class InnovatorDatabase : System.IDisposable, Aras.Server.Core.IInnovatorDatabase
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → InnovatorDatabase

Implements [IDisposable](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable), IInnovatorDatabase

### Properties

```cs
public int CommandTimeout { get; set; };
public ConnectionState ConnectionState { get; };
public string DatabaseServerName { get; };
public string EngineEdition { get; };
public bool HasActiveTransaction { get; };
```

### Methods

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

## InnovatorDatabaseException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class InnovatorDatabaseException : System.Exception
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorDatabaseException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public InnovatorDatabaseException();
public InnovatorDatabaseException(string msg);
public InnovatorDatabaseException(string msg, Exception innerException);
```

## InnovatorDatabaseInteractor Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public abstract class InnovatorDatabaseInteractor : Aras.Server.Core.IInnovatorDatabaseCommonInteractions
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → InnovatorDatabaseInteractor

Implements IInnovatorDatabaseCommonInteractions

### Properties

```cs
public ConnectionState ConnectionState { get; };
public string ConnectionString { get; };
public SqlConnection CurrentConnection { get; };
public SqlTransaction CurrentTransaction { get; };
public IsolationLevel DbIsolationLevel { get; };
public bool HasActiveTransaction { get; };
public bool IsDebugMode { get; };
```

### Methods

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

## InnovatorDataSet Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class InnovatorDataSet : System.IDisposable
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → InnovatorDataSet

Implements [IDisposable](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable)

### Constructors

```cs
public InnovatorDataSet(DataSet dataSet);
```

### Properties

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

### Methods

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

## InnovatorDBCommandParameterCollection Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class InnovatorDBCommandParameterCollection
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → InnovatorDBCommandParameterCollection

## InnovatorException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class InnovatorException : System.Exception
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorException

Attributes [ObsoleteAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.obsoleteattribute), [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public InnovatorException();
```

### Fields

```cs
public string detail;
public string faultactor;
public string faultcode;
public string faultstring;
public string serverMessageXml;
```

## InnovatorGlobal Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class InnovatorGlobal : System.Web.HttpApplication
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [HttpApplication](https://docs.microsoft.com/en-us/dotnet/api/system.web.httpapplication) → InnovatorGlobal

### Constructors

```cs
public InnovatorGlobal();
```

## InnovatorServerAuthenticationException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class InnovatorServerAuthenticationException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → InnovatorServerAuthenticationException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public InnovatorServerAuthenticationException();
public InnovatorServerAuthenticationException(string message);
public InnovatorServerAuthenticationException(string message, Exception innerException);
```

### Methods

```cs
public void GetObjectData(SerializationInfo info, StreamingContext context);
public void ToSoapFault(XmlDocument faultDom);
```

## InnovatorServerConfig Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class InnovatorServerConfig : Aras.Web.Configuration.ServerConfig
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ServerConfig → InnovatorServerConfig

### Properties

```cs
public ClientLogOnPolicy ClientLogOnPolicy { get; };
```

### Methods

```cs
public string GetDBListAsXml();
public object GetOperatingParameter(string parameterName, object defaultValue);
public static InnovatorServerConfig GetServerConfig();
public XmlDocument GetXmlConfig();
```

## InnovatorServerException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class InnovatorServerException : System.Exception
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public InnovatorServerException();
public InnovatorServerException(XmlNode faultDom);
public InnovatorServerException(string message);
public InnovatorServerException(string message, Exception innerException);
```

### Methods

```cs
public void GetObjectData(SerializationInfo info, StreamingContext context);
public void ToSoapFault(XmlDocument faultDom);
```

## InnovatorSQLServerDatabase Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class InnovatorSQLServerDatabase : Aras.Server.Core.InnovatorDatabase
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → InnovatorDatabase → InnovatorSQLServerDatabase

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute), [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

### Constructors

```cs
public InnovatorSQLServerDatabase(XmlElement dbConnectionNode);
```

### Properties

```cs
public string DatabaseServerName { get; };
public string EngineEdition { get; };
```

### Methods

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

## InnovatorSQLServerDatabaseInteractor Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class InnovatorSQLServerDatabaseInteractor : Aras.Server.Core.InnovatorDatabaseInteractor
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → InnovatorDatabaseInteractor → InnovatorSQLServerDatabaseInteractor

### Constructors

```cs
public InnovatorSQLServerDatabaseInteractor(string connectionString, IsolationLevel isolationLevel);
public InnovatorSQLServerDatabaseInteractor(string connectionString, IsolationLevel isolationLevel, bool isDebugMode);
```

### Properties

```cs
public ConnectionState ConnectionState { get; };
public bool HasActiveTransaction { get; };
```

### Methods

```cs
public void BeginTransaction(IsolationLevel isolationLevel);
public void CloseConnection();
public void CommitTransaction();
public void OpenConnection();
public void RollbackAndClose();
public void RollbackTransaction();
```

## InsufficientPermissionsException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class InsufficientPermissionsException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → InsufficientPermissionsException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public InsufficientPermissionsException();
public InsufficientPermissionsException(string message);
public InsufficientPermissionsException(string message, Exception innerException);
```

## InvalidEffectiveDateValueException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class InvalidEffectiveDateValueException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → InvalidEffectiveDateValueException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public InvalidEffectiveDateValueException();
public InvalidEffectiveDateValueException(string message);
public InvalidEffectiveDateValueException(string message, Exception innerException);
```

## InvalidIsolationLevelException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class InvalidIsolationLevelException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → InvalidIsolationLevelException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public InvalidIsolationLevelException();
public InvalidIsolationLevelException(string faultMessage);
public InvalidIsolationLevelException(string message, Exception innerException);
```

## InvalidSuperUserIdException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class InvalidSuperUserIdException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → InvalidSuperUserIdException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public InvalidSuperUserIdException();
public InvalidSuperUserIdException(string faultMessage);
public InvalidSuperUserIdException(string message, Exception innerException);
```

## InvalidWhereClauseException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class InvalidWhereClauseException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → InvalidWhereClauseException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public InvalidWhereClauseException();
public InvalidWhereClauseException(string message);
public InvalidWhereClauseException(string faultMessage, Exception innerException);
```

## IOMConnection Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class IOMConnection : Aras.IOM.ServerConnectionBase
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ServerConnectionBase → IOMConnection

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

### Fields

```cs
public CallContext CCO;
```

### Methods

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

## IOnAddServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnAddServerMethod
```

### Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnAddEventArgs eventData, XmlDocument outDom);
```

## IOnAfterAddServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnAfterAddServerMethod
```

### Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnAfterAddEventArgs eventData, XmlDocument outDom);
```

## IOnAfterCopyServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnAfterCopyServerMethod
```

### Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnAfterCopyEventArgs eventData, XmlDocument outDom);
```

## IOnAfterDeleteServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnAfterDeleteServerMethod
```

### Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnAfterDeleteEventArgs eventData, XmlDocument outDom);
```

## IOnAfterPromoteServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnAfterPromoteServerMethod
```

### Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnAfterPromoteEventArgs eventData, XmlDocument outDom);
```

## IOnAfterResetLifecycleServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnAfterResetLifecycleServerMethod
```

### Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnAfterResetLifecycleEventArgs eventData, XmlDocument outDom);
```

## IOnAfterSyncAddServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnAfterSyncAddServerMethod
```

### Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnAfterSyncAddEventArgs eventData, XmlDocument outDom);
```

## IOnAfterSyncUpdateServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnAfterSyncUpdateServerMethod
```

### Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnAfterSyncUpdateEventArgs eventData, XmlDocument outDom);
```

## IOnAfterUpdateServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnAfterUpdateServerMethod
```

### Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnAfterUpdateEventArgs eventData, XmlDocument outDom);
```

## IOnAfterVersionServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnAfterVersionServerMethod
```

### Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, AfterVersionEventArgs eventData, XmlDocument outDom);
```

## IOnBeforeDeleteServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnBeforeDeleteServerMethod
```

### Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnBeforeDeleteEventArgs eventData, XmlDocument outDom);
```

## IOnBeforePromoteServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnBeforePromoteServerMethod
```

### Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnBeforePromoteEventArgs eventData, XmlDocument outDom);
```

## IOnBeforeSyncUpdateServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnBeforeSyncUpdateServerMethod
```

### Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnBeforeSyncUpdateEventArgs eventData, XmlDocument outDom);
```

## IOnBeforeUpdateServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnBeforeUpdateServerMethod
```

### Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnBeforeUpdateEventArgs eventData, XmlDocument outDom);
```

## IOnDeleteServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnDeleteServerMethod
```

### Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnDeleteEventArgs eventData, XmlDocument outDom);
```

## IOnFailedLoginInnovatorServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnFailedLoginInnovatorServerMethod
```

### Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, FailedLoginEventArgs eventData, XmlDocument outDom);
```

## IOnGetServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnGetServerMethod
```

### Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnGetEventArgs eventData, XmlDocument outDom);
```

## IOnLogoutInnovatorServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnLogoutInnovatorServerMethod
```

### Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, LogoutEventArgs eventData, XmlDocument outDom);
```

## IOnPromoteServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnPromoteServerMethod
```

### Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnPromoteEventArgs eventData, XmlDocument outDom);
```

## IOnSuccessfulLoginInnovatorServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnSuccessfulLoginInnovatorServerMethod
```

### Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, SuccessfulLoginEventArgs eventData, XmlDocument outDom);
```

## IOnUpdateServerMethod Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IOnUpdateServerMethod
```

### Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnUpdateEventArgs eventData, XmlDocument outDom);
```

## IQueueProcessingModule Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface IQueueProcessingModule
```

### Methods

```cs
public QueueProcessingCycle GetQueueProcessingCycle(XmlDocument inDom);
```

## ItemAnalysisException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ItemAnalysisException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ItemAnalysisException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public ItemAnalysisException();
public ItemAnalysisException(string faultMessage);
public ItemAnalysisException(string faultMessage, Exception innerException);
```

## ItemCannotBeLockedException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ItemCannotBeLockedException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ItemCannotBeLockedException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public ItemCannotBeLockedException();
public ItemCannotBeLockedException(string message);
public ItemCannotBeLockedException(string message, Exception innerException);
```

## ItemErrorException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ItemErrorException : System.Exception
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → ItemErrorException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public ItemErrorException();
public ItemErrorException(Item error);
public ItemErrorException(string message);
public ItemErrorException(string message, Exception ex);
```

### Properties

```cs
public Item Error { get; };
```

### Methods

```cs
public void GetObjectData(SerializationInfo info, StreamingContext context);
```

## ItemIsAlreadyLockedException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ItemIsAlreadyLockedException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ItemIsAlreadyLockedException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public ItemIsAlreadyLockedException();
public ItemIsAlreadyLockedException(string message);
public ItemIsAlreadyLockedException(string message, Exception innerException);
```

## ItemIsLockedBySomeoneElseException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ItemIsLockedBySomeoneElseException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ItemIsLockedBySomeoneElseException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public ItemIsLockedBySomeoneElseException();
public ItemIsLockedBySomeoneElseException(string message);
public ItemIsLockedBySomeoneElseException(string message, Exception innerException);
```

## ItemIsLockedException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ItemIsLockedException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ItemIsLockedException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public ItemIsLockedException();
public ItemIsLockedException(string message);
public ItemIsLockedException(string message, Exception innerException);
```

## ItemIsNotLockedException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ItemIsNotLockedException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ItemIsNotLockedException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public ItemIsNotLockedException();
public ItemIsNotLockedException(string message);
public ItemIsNotLockedException(string message, Exception innerException);
```

## ItemMethods Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ItemMethods : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → ItemMethods

### Methods

```cs
public void AddRelationship(ref XmlDocument relationshipDom, ref XmlDocument responseDom);
public void GetAffectedItems(XmlDocument inDom, XmlDocument outDom);
public bool isLocked(ref string itemTypeId, ref string itemId, ref XmlDocument outDom);
public void LockItem(XmlDocument itemDom, XmlDocument responseDom);
public void PurgeItem(XmlDocument inDom, XmlDocument outDom);
public void UnlockItem(XmlDocument itemDom, XmlDocument responseDom);
```

## ItemNotAllowedForVersionException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ItemNotAllowedForVersionException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ItemNotAllowedForVersionException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public ItemNotAllowedForVersionException();
public ItemNotAllowedForVersionException(string faultMessage);
public ItemNotAllowedForVersionException(string message, Exception innerException);
```

## ItemNotFoundException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ItemNotFoundException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ItemNotFoundException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public ItemNotFoundException();
public ItemNotFoundException(string message);
public ItemNotFoundException(string message, Exception innerException);
```

## ItemTypeInfo Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ItemTypeInfo : Aras.IOME.ICacheable
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ItemTypeInfo

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

Implements ICacheable

### Methods

```cs
public string[] GetGuidsItemDependsOn();
```

## ItemTypeNotFoundException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ItemTypeNotFoundException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ItemTypeNotFoundException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public ItemTypeNotFoundException();
public ItemTypeNotFoundException(string message);
public ItemTypeNotFoundException(string message, Exception innerException);
```

## ItemTypeNotVersionableException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ItemTypeNotVersionableException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ItemTypeNotVersionableException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public ItemTypeNotVersionableException();
public ItemTypeNotVersionableException(string faultMessage);
public ItemTypeNotVersionableException(string message, Exception innerException);
```

## ITokenProtectedFunctionsPublicAPI Interface

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public interface ITokenProtectedFunctionsPublicAPI
```

### Properties

```cs
public string FunctionProtectionToken { get; };
```

## Lifecycle Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class Lifecycle : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → Lifecycle

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

### Methods

```cs
public void GetItemNextStates(XmlDocument inDom, XmlDocument outDom);
public void PromoteItem(XmlDocument inDom, XmlDocument outDom);
public void ResetLifecycle(ref XmlDocument inDom, ref XmlDocument outDom);
public void SetDefaultLifecycle(ref XmlDocument inDom, ref XmlDocument outDom);
```

## LifeCycleMapInfo Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class LifeCycleMapInfo : Aras.IOME.ICacheable
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → LifeCycleMapInfo

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute), [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

Implements ICacheable

### Properties

```cs
public string Id { get; };
public string Name { get; };
public LifeCycleStateInfo StartState { get; };
```

### Methods

```cs
public string[] GetGuidsItemDependsOn();
```

## LifeCycleStateInfo Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class LifeCycleStateInfo : Aras.IOME.ICacheable
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → LifeCycleStateInfo

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute), [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

Implements ICacheable

### Properties

```cs
public string Id { get; };
public string Name { get; };
```

### Methods

```cs
public string[] GetGuidsItemDependsOn();
```

## LifeCycleTransitionInfo Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class LifeCycleTransitionInfo
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → LifeCycleTransitionInfo

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

### Properties

```cs
public LifeCycleStateInfo FromState { get; };
public string Id { get; };
public LifeCycleMapInfo LifeCycleMap { get; };
public IdentityInfo Role { get; };
public LifeCycleStateInfo ToState { get; };
```

## ListInfo Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ListInfo : Aras.IOME.ICacheable
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ListInfo

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

Implements ICacheable

### Methods

```cs
public string[] GetGuidsItemDependsOn();
```

## LogoutEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class LogoutEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → LogoutEventArgs

### Properties

```cs
public string LoginName { get; };
```

## MacPolicyException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class MacPolicyException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → MacPolicyException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public MacPolicyException();
public MacPolicyException(string faultMessage);
public MacPolicyException(string message, Exception innerException);
```

## MissingCriteriaException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class MissingCriteriaException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → MissingCriteriaException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public MissingCriteriaException();
public MissingCriteriaException(string faultMessage);
public MissingCriteriaException(string message, Exception innerException);
```

## ModuleParseToDate Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public abstract class ModuleParseToDate
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ModuleParseToDate

### Methods

```cs
public static string parseFromDate(DateTime dateTime, string datePattern);
public static string parseFromDate(DateTime dateTime, string datePattern, IFormatProvider formatProvider);
public static DateTime parseToDate(string dateString, string datePattern);
```

## NeitherTypeNorTypeIdIsSpecifiedException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class NeitherTypeNorTypeIdIsSpecifiedException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → NeitherTypeNorTypeIdIsSpecifiedException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public NeitherTypeNorTypeIdIsSpecifiedException();
public NeitherTypeNorTypeIdIsSpecifiedException(string message);
public NeitherTypeNorTypeIdIsSpecifiedException(string message, Exception innerException);
```

## OnAddEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class OnAddEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnAddEventArgs

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

### Methods

```cs
public void BaseAddItem();
public void BaseAddItem(bool ignorePermissions);
```

## OnAfterAddEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class OnAfterAddEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnAfterAddEventArgs

### Properties

```cs
public string Id { get; };
public IEnumerable<String> IdList { get; };
public string TypeId { get; };
```

## OnAfterCopyEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class OnAfterCopyEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnAfterCopyEventArgs

### Properties

```cs
public Dictionary<String, CopiedItemInfo> CopyResults { get; };
```

## OnAfterDeleteEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class OnAfterDeleteEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnAfterDeleteEventArgs

### Properties

```cs
public string Id { get; };
public IEnumerable<String> IdList { get; };
```

## OnAfterPromoteEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class OnAfterPromoteEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnAfterPromoteEventArgs

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

### Properties

```cs
public IDictionary<String, LifeCycleTransitionInfo> ItemTransitions { get; };
```

## OnAfterResetLifecycleEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class OnAfterResetLifecycleEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnAfterResetLifecycleEventArgs

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

### Properties

```cs
public IDictionary<String, ResetDefaultLifecycleInfo> ItemResetInfoDict { get; };
public LifecycleResetType LifecycleResetType { get; };
```

## OnAfterSyncAddEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class OnAfterSyncAddEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnAfterSyncAddEventArgs

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

### Properties

```cs
public string Id { get; };
public IEnumerable<String> IdList { get; };
public string TypeId { get; };
```

## OnAfterSyncUpdateEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class OnAfterSyncUpdateEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnAfterSyncUpdateEventArgs

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

### Properties

```cs
public string Id { get; };
public IEnumerable<String> IdList { get; };
public string TypeId { get; };
```

## OnAfterUpdateEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class OnAfterUpdateEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnAfterUpdateEventArgs

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

### Properties

```cs
public string Id { get; };
```

## OnBeforeDeleteEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class OnBeforeDeleteEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnBeforeDeleteEventArgs

### Properties

```cs
public string Id { get; };
public IEnumerable<String> IdList { get; };
```

## OnBeforePromoteEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class OnBeforePromoteEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnBeforePromoteEventArgs

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

### Properties

```cs
public IDictionary<String, LifeCycleTransitionInfo> ItemTransitions { get; };
```

## OnBeforeSyncUpdateEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class OnBeforeSyncUpdateEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnBeforeSyncUpdateEventArgs

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

### Properties

```cs
public string Id { get; };
public IEnumerable<String> IdList { get; };
public string TypeId { get; };
```

## OnBeforeUpdateEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class OnBeforeUpdateEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnBeforeUpdateEventArgs

### Properties

```cs
public string Id { get; };
public IEnumerable<String> IdList { get; };
```

## OnDeleteEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class OnDeleteEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnDeleteEventArgs

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

### Methods

```cs
public void BaseDeleteItem(XmlDocument outDom);
public void BaseDeleteItem(XmlDocument outDom, bool forceIgnorePermissions);
```

## OnGetEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class OnGetEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnGetEventArgs

### Properties

```cs
public bool ForceIgnorePermissions { get; };
public bool TemporaryFlagForIR058161PreventsExceptionThrownFromGetItem { get; set; };
```

### Methods

```cs
public void BaseGetItem(XmlDocument outDom);
public void BaseGetItem(XmlDocument outDom, bool forceIgnorePermissions);
```

## OnPromoteEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class OnPromoteEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnPromoteEventArgs

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

### Properties

```cs
public string ToStateName { get; };
```

### Methods

```cs
public void BasePromoteItem();
```

## OnUpdateEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class OnUpdateEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → OnUpdateEventArgs

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

### Methods

```cs
public void BaseUpdateItem(XmlDocument responseDom);
public void BaseUpdateItem(XmlDocument responseDom, bool forceIgnorePermissions);
```

## PasswordExpiredException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class PasswordExpiredException : Aras.Server.Core.InnovatorServerAuthenticationException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → InnovatorServerAuthenticationException → PasswordExpiredException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public PasswordExpiredException();
public PasswordExpiredException(string message);
public PasswordExpiredException(string message, Exception innerException);
```

### Methods

```cs
public void GetObjectData(SerializationInfo info, StreamingContext context);
public void ToSoapFault(XmlDocument faultDom);
```

## PatternMismatchException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class PatternMismatchException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → PatternMismatchException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public PatternMismatchException();
public PatternMismatchException(string message);
public PatternMismatchException(string message, Exception innerException);
```

## Permissions Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class Permissions : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → Permissions

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

### Methods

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

## PermissionsException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class PermissionsException : Aras.Server.Core.AuthenticationBrokerValidationException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → AuthenticationBrokerValidationException → PermissionsException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public PermissionsException();
public PermissionsException(string message);
public PermissionsException(string message, Exception exception);
```

### Properties

```cs
public string Message { get; };
```

## PermissionsNoCanAddFoundException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class PermissionsNoCanAddFoundException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → PermissionsNoCanAddFoundException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public PermissionsNoCanAddFoundException();
public PermissionsNoCanAddFoundException(string message);
public PermissionsNoCanAddFoundException(string message, Exception innerException);
```

## PropertiesAreNotUniqueException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class PropertiesAreNotUniqueException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → PropertiesAreNotUniqueException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public PropertiesAreNotUniqueException();
public PropertiesAreNotUniqueException(string message);
public PropertiesAreNotUniqueException(string message, Exception innerException);
```

## PropertyValidator Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class PropertyValidator
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → PropertyValidator

### Properties

```cs
public Regex PropertyNameValidationByReservedWordsRegex { get; };
```

## PropertyValue4ClassificationIsInvalidException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class PropertyValue4ClassificationIsInvalidException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → PropertyValue4ClassificationIsInvalidException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public PropertyValue4ClassificationIsInvalidException();
public PropertyValue4ClassificationIsInvalidException(string message);
public PropertyValue4ClassificationIsInvalidException(string message, Exception innerException);
```

## PropertyValueFormatException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class PropertyValueFormatException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → PropertyValueFormatException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public PropertyValueFormatException();
public PropertyValueFormatException(string message);
public PropertyValueFormatException(string message, Exception innerException);
```

## PropertyValueOverflowException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class PropertyValueOverflowException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → PropertyValueOverflowException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public PropertyValueOverflowException();
public PropertyValueOverflowException(string message);
public PropertyValueOverflowException(string message, Exception innerException);
```

## RelationshipTypeNotFoundException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class RelationshipTypeNotFoundException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → RelationshipTypeNotFoundException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public RelationshipTypeNotFoundException();
public RelationshipTypeNotFoundException(string faultMessage);
public RelationshipTypeNotFoundException(string message, Exception innerException);
```

## ReplicationException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ReplicationException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ReplicationException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public ReplicationException();
public ReplicationException(string faultMessage);
public ReplicationException(string message, Exception innerException);
```

## ResetDefaultLifecycleInfo Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ResetDefaultLifecycleInfo
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ResetDefaultLifecycleInfo

### Constructors

```cs
public ResetDefaultLifecycleInfo();
```

### Properties

```cs
public string NewLifecycleId { get; set; };
public string NewLifecycleStateId { get; set; };
public string OldLifecycleId { get; set; };
public string OldLifecycleStateId { get; set; };
```

## RevisionValueNotFoundException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class RevisionValueNotFoundException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → RevisionValueNotFoundException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public RevisionValueNotFoundException();
public RevisionValueNotFoundException(string faultMessage);
public RevisionValueNotFoundException(string message, Exception innerException);
```

## ServerConfigException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ServerConfigException : System.Exception
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → ServerConfigException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public ServerConfigException();
public ServerConfigException(string message);
public ServerConfigException(string message, Exception innerException);
```

## ServerEnvironment Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ServerEnvironment
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ServerEnvironment

### Methods

```cs
public string GetTempFolderPath();
public string TransformUrl(string inputUrl, bool forServer);
public string TransformUrl(string inputUrl, NameValueCollection table, bool forServer);
```

## ServerLocaleCannotBeDetectedException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class ServerLocaleCannotBeDetectedException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → ServerLocaleCannotBeDetectedException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public ServerLocaleCannotBeDetectedException();
public ServerLocaleCannotBeDetectedException(string faultMessage);
public ServerLocaleCannotBeDetectedException(string message, Exception innerException);
```

## SPHttpHandler Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class SPHttpHandler : System.IDisposable, System.Web.IHttpHandler
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → SPHttpHandler

Implements [IDisposable](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable), [IHttpHandler](https://docs.microsoft.com/en-us/dotnet/api/system.web.ihttphandler)

### Constructors

```cs
public SPHttpHandler();
```

### Properties

```cs
public bool IsReusable { get; };
```

### Methods

```cs
public void Dispose();
public ICredentials GetDedicatedUserCredentials();
public void ProcessRequest(HttpContext context);
```

## Startup Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class Startup : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → Startup

### Methods

```cs
public void debuglog(string reason, object msg);
public void InnovatorServerMain();
```

## StructureBrowser Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class StructureBrowser : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → StructureBrowser

### Constructors

```cs
public StructureBrowser(ref CallContext callContext);
```

### Fields

```cs
public Dictionary<String, String[]> itemPropertiesToSelect;
public Dictionary<String, String[]> itemTypeRelshipsToSelect;
public Dictionary<String, String[]> polyItemSourcesToSelect;
public Dictionary<String, String[]> relshipPropertiesToSelect;
```

### Properties

```cs
public string differentColor { get; set; };
public string differentRevisionsColor { get; set; };
public string equalColor { get; set; };
```

### Methods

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

## StructureItem Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class StructureItem
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → StructureItem

Attributes [XmlRootAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.xml.serialization.xmlrootattribute), [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public StructureItem();
public StructureItem(InnovatorDataSet rs);
public StructureItem(string id, InnovatorDataSet rs);
```

### Properties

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

### Methods

```cs
public StructureItem AddChildItem(StructureItem node);
public object Clone();
public int CompareTo(StructureItem other);
public void CompareTo(StructureItem other, bool withChildItems);
public int GetItemCount(bool includeSubtrees);
public string ToString();
public string ToString(bool includeSubtrees);
```

## StructureItemCollection Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class StructureItemCollection
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → StructureItemCollection

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Properties

```cs
public int Count { get; };
public StructureItem this[int index] { get; };
```

### Methods

```cs
public int Add(StructureItem node);
public void AddRange(StructureItem[] nodes);
```

## SuccessfulLoginEventArgs Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class SuccessfulLoginEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → SuccessfulLoginEventArgs

### Properties

```cs
public string LoginName { get; };
```

## SystemEventLogger Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class SystemEventLogger
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → SystemEventLogger

### Methods

```cs
public void CreateSystemLogRecord(string eventType, string methodName, string loginName, string comment);
```

## TagIsNotFoundInRequestException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class TagIsNotFoundInRequestException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → TagIsNotFoundInRequestException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public TagIsNotFoundInRequestException();
public TagIsNotFoundInRequestException(string faultMessage);
public TagIsNotFoundInRequestException(string message, Exception innerException);
```

## TagItemIsNotFoundInRequestException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class TagItemIsNotFoundInRequestException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → TagItemIsNotFoundInRequestException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public TagItemIsNotFoundInRequestException();
public TagItemIsNotFoundInRequestException(string faultMessage);
public TagItemIsNotFoundInRequestException(string message, Exception innerException);
```

## TagItemIsNotFoundInResponseException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class TagItemIsNotFoundInResponseException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → TagItemIsNotFoundInResponseException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public TagItemIsNotFoundInResponseException();
public TagItemIsNotFoundInResponseException(string faultMessage);
public TagItemIsNotFoundInResponseException(string message, Exception innerException);
```

## Tasks Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class Tasks : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → Tasks

## TokenTimeoutException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class TokenTimeoutException : Aras.Server.Core.AuthenticationBrokerValidationException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → AuthenticationBrokerValidationException → TokenTimeoutException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public TokenTimeoutException();
public TokenTimeoutException(string message);
public TokenTimeoutException(string message, Exception exception);
```

### Properties

```cs
public string Message { get; };
```

## Transaction Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class Transaction : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → Transaction

### Methods

```cs
public void TransactionExecutePostMethods();
public void TransactionSendPromoteEmails();
public void TransactionSendWorkflowEmails();
```

## Transformation Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class Transformation : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → Transformation

### Methods

```cs
public string Substitution(string body, bool doEscape4Xml, string matchName, XmlElement xmlDom);
public string SubstitutionStage1(ref string body);
```

## UpdateCheckSettings Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class UpdateCheckSettings
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → UpdateCheckSettings

### Constructors

```cs
public UpdateCheckSettings();
```

### Properties

```cs
public int Interval { get; };
```

## UpdateItemProxy Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class UpdateItemProxy : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → UpdateItemProxy

### Methods

```cs
public void UpdateItem(XmlDocument itemDom, XmlDocument responseDom);
```

## UserInfo Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class UserInfo : Aras.IOME.ICacheable
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → UserInfo

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

Implements ICacheable

### Properties

```cs
public string Id { get; };
public string LoginName { get; };
public bool LogOnEnabled { get; };
```

### Methods

```cs
public string[] GetGuidsItemDependsOn();
```

## Utilities Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class Utilities : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → Utilities

### Methods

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

## Variables Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class Variables : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → Variables

### Fields

```cs
public const string CountLicensesVarId = @"240291675754464CB9E0288C17D8A02B";
public const string CreatePrivateKeyVarId = @"83DECDA1E04E4505B28B17658AD1D934";
```

### Properties

```cs
public InnovatorDatabase InnDatabase { get; };
```

### Methods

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

## VersionInfoContentException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class VersionInfoContentException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → VersionInfoContentException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public VersionInfoContentException();
public VersionInfoContentException(string faultMessage);
public VersionInfoContentException(string message, Exception innerException);
```

## Workflow Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class Workflow : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → Workflow

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

### Methods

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

## WrongCacheRegistrationException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class WrongCacheRegistrationException : System.Exception
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → WrongCacheRegistrationException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public WrongCacheRegistrationException();
public WrongCacheRegistrationException(string message);
public WrongCacheRegistrationException(string message, Exception ex);
```

## WrongTokenFormatException Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class WrongTokenFormatException : Aras.Server.Core.AuthenticationBrokerValidationException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → AuthenticationBrokerValidationException → WrongTokenFormatException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public WrongTokenFormatException();
public WrongTokenFormatException(string message);
public WrongTokenFormatException(string message, Exception exception);
```

### Properties

```cs
public string Message { get; };
```

## XML Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class XML : Aras.Server.Core.CCProxy
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → XML

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

### Methods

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

## XmlProxy Class

- Namespace: Aras.Server.Core
- Assemblies: Aras.Server.Core

```cs
public class XmlProxy : Aras.Server.Core.XML
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → CCProxy → XML → XmlProxy

### Methods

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

# Aras.Server.Core.AccessControl

## EnvironmentAttribute Class

- Namespace: Aras.Server.Core.AccessControl
- Assemblies: Aras.Server.Core

```cs
public class EnvironmentAttribute
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → EnvironmentAttribute

### Properties

```cs
public Type DotNetType { get; };
public string Name { get; };
```

### Methods

```cs
public void SetValue(object value);
```

## EnvironmentAttributeEvaluationException Class

- Namespace: Aras.Server.Core.AccessControl
- Assemblies: Aras.Server.Core

```cs
public class EnvironmentAttributeEvaluationException : System.Exception
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → EnvironmentAttributeEvaluationException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public EnvironmentAttributeEvaluationException();
public EnvironmentAttributeEvaluationException(string message);
public EnvironmentAttributeEvaluationException(string message, Exception innerException);
```

### Properties

```cs
public string EnvironmentAttributeName { get; };
```

### Methods

```cs
public void GetObjectData(SerializationInfo info, StreamingContext context);
```

## EnvironmentAttributeExecutionContext Class

- Namespace: Aras.Server.Core.AccessControl
- Assemblies: Aras.Server.Core

```cs
public class EnvironmentAttributeExecutionContext
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → EnvironmentAttributeExecutionContext

### Constructors

```cs
public EnvironmentAttributeExecutionContext();
```

## IEnvironmentAttributeMethod Interface

- Namespace: Aras.Server.Core.AccessControl
- Assemblies: Aras.Server.Core

```cs
public interface IEnvironmentAttributeMethod
```

### Methods

```cs
public void Execute(EnvironmentAttribute attribute, EnvironmentAttributeExecutionContext context);
```

## InvalidEnvironmentAttributeTypeException Class

- Namespace: Aras.Server.Core.AccessControl
- Assemblies: Aras.Server.Core

```cs
public class InvalidEnvironmentAttributeTypeException : System.Exception
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InvalidEnvironmentAttributeTypeException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public InvalidEnvironmentAttributeTypeException();
public InvalidEnvironmentAttributeTypeException(string message);
public InvalidEnvironmentAttributeTypeException(string message, Exception innerException);
```

# Aras.Server.Core.AccessControl.Mandatory

## IEnvironmentAttributeModule Interface

- Namespace: Aras.Server.Core.AccessControl.Mandatory
- Assemblies: Aras.Server.Core

```cs
public interface IEnvironmentAttributeModule
```

### Methods

```cs
public string SerializeEvaluatedEnvironmentAttributes();
```

# Aras.Server.Core.Configurator

## Constant\<T> Class

- Namespace: Aras.Server.Core.Configurator
- Assemblies: Aras.Server.Core

```cs
public class Constant<T>
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → Constant\<T>

### Constructors

```cs
public Constant<T>();
public Constant<T>(T value);
```

### Properties

```cs
public T Value { get; set; };
public Type ValueType { get; };
```

## DataType Enum

- Namespace: Aras.Server.Core.Configurator
- Assemblies: Aras.Server.Core

```cs
public enum DataType
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum) → DataType

### Fields

```cs
{
  String = 0,
  Int = 1,
  DateTime = 2,
}
```

## Enum Class

- Namespace: Aras.Server.Core.Configurator
- Assemblies: Aras.Server.Core

```cs
public class Enum
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → Enum

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute), [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

### Constructors

```cs
public Enum(Nullable<DataType> dataType);
```

### Properties

```cs
public Nullable<DataType> DataType { get; };
public string Id { get; set; };
public string Name { get; set; };
public IEnumerable<INamedConstant> NamedConstantList { get; };
```

### Methods

```cs
public Enum AddNamedConstant(INamedConstant namedConstant);
public Enum AddNamedConstant(string id, string name, T value);
public INamedConstant FindNamedConstantById(string namedConstantId);
```

## ExpressionBase Class

- Namespace: Aras.Server.Core.Configurator
- Assemblies: Aras.Server.Core

```cs
public abstract class ExpressionBase
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ExpressionBase

### Properties

```cs
public ExpressionType ExpressionType { get; };
public ObservableList<ExpressionBase> InnerExpressions { get; };
```

## ExpressionCombinator Class

- Namespace: Aras.Server.Core.Configurator
- Assemblies: Aras.Server.Core

```cs
public abstract class ExpressionCombinator
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ExpressionCombinator

Attributes [ExtensionAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.extensionattribute)

### Methods

```cs
public static IEnumerable<IEnumerable`1> GetCombinations(IEnumerable<IEnumerable`1> sequences);
```

## ExpressionConverter Class

- Namespace: Aras.Server.Core.Configurator
- Assemblies: Aras.Server.Core

```cs
public class ExpressionConverter
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ExpressionConverter

### Constructors

```cs
public ExpressionConverter();
```

### Properties

```cs
public ExpressionConverter Instance { get; };
```

### Methods

```cs
public ExpressionBase FromXml(XmlNode expressionNode);
public XmlElement ToXml(ExpressionBase expression);
```

## ExpressionLogical Class

- Namespace: Aras.Server.Core.Configurator
- Assemblies: Aras.Server.Core

```cs
public class ExpressionLogical : Aras.Server.Core.Configurator.ExpressionBase
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ExpressionBase → ExpressionLogical

### Constructors

```cs
public ExpressionLogical(ExpressionType expressionType);
```

### Properties

```cs
public List<ExpressionTerm> InnerTerms { get; };
```

## ExpressionSortComparer Class

- Namespace: Aras.Server.Core.Configurator
- Assemblies: Aras.Server.Core

```cs
public class ExpressionSortComparer : System.Collections.Generic.IComparer<ExpressionBase>
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ExpressionSortComparer

Implements [IComparer\<ExpressionBase>](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.icomparer-1)

### Constructors

```cs
public ExpressionSortComparer();
```

### Methods

```cs
public int Compare(ExpressionBase x, ExpressionBase y);
```

## ExpressionTerm Class

- Namespace: Aras.Server.Core.Configurator
- Assemblies: Aras.Server.Core

```cs
public class ExpressionTerm : Aras.Server.Core.Configurator.ExpressionBase, System.IEquatable<ExpressionTerm>, Aras.Server.Core.Configurator.ITerm
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ExpressionBase → ExpressionTerm

Implements [IEquatable\<ExpressionTerm>](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1), ITerm

### Constructors

```cs
public ExpressionTerm(TermOperator operator, ITermOperand operandLeft, ITermOperand operandRight);
```

### Properties

```cs
public ExpressionType ExpressionType { get; };
public ITermOperand OperandLeft { get; };
public ITermOperand OperandRight { get; };
public TermOperator Operator { get; };
```

### Methods

```cs
public bool Equals(object obj);
public bool Equals(ExpressionTerm other);
public int GetHashCode();
```

## ExpressionTermFlyweightFactory Class

- Namespace: Aras.Server.Core.Configurator
- Assemblies: Aras.Server.Core

```cs
public class ExpressionTermFlyweightFactory : Aras.Server.Core.Configurator.TermFlyweightFactory, Aras.Server.Core.Configurator.IExpressionTermFlyweightFactory
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → TermFlyweightFactory → ExpressionTermFlyweightFactory

Implements IExpressionTermFlyweightFactory

### Properties

```cs
public IExpressionTermFlyweightFactory Instance { get; };
```

### Methods

```cs
public ExpressionTerm GetExpressionTerm(TermOperator termOperator, ITermOperand operandLeft, ITermOperand operandRight);
```

## ExpressionToStringNotationConverter Class

- Namespace: Aras.Server.Core.Configurator
- Assemblies: Aras.Server.Core

```cs
public class ExpressionToStringNotationConverter : Aras.Server.Core.Configurator.IStringNotationConverter
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ExpressionToStringNotationConverter

Implements IStringNotationConverter

### Constructors

```cs
public ExpressionToStringNotationConverter(IEnumerable<Variable> variablesContainer);
```

### Methods

```cs
public string ConvertExpressionToStringNotation(ExpressionBase expression);
```

## ExpressionType Enum

- Namespace: Aras.Server.Core.Configurator
- Assemblies: Aras.Server.Core

```cs
public enum ExpressionType
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum) → ExpressionType

### Fields

```cs
{
  AND = 0,
  OR = 1,
  NOT = 2,
  IMPLICATION = 3,
  Term = 4,
  ExactlyOne = 5,
  AtLeastOne = 6,
  AtMostOne = 7,
}
```

## ExpressionTypeParse Class

- Namespace: Aras.Server.Core.Configurator
- Assemblies: Aras.Server.Core

```cs
public abstract class ExpressionTypeParse
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ExpressionTypeParse

### Methods

```cs
public static bool TryParseNodeToExpressionType(string nodeName, bool ignoreCase, out ExpressionType expressionType);
```

## GetScopeStructureOutputBase Class

- Namespace: Aras.Server.Core.Configurator
- Assemblies: Aras.Server.Core

```cs
public class GetScopeStructureOutputBase
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → GetScopeStructureOutputBase

### Constructors

```cs
public GetScopeStructureOutputBase(IServerConnection iomConnection);
```

### Properties

```cs
public IServerConnection IomConnection { get; };
```

### Methods

```cs
public void ExtendNamedConstant(Item namedConstantItem);
public void ExtendRule(Item ruleItem);
public void ExtendScope(Item scopeItem);
public void ExtendVariable(Item variableItem);
public void Init(XmlElement requestItem, Scope scope);
```

## IExpressionTermFlyweightFactory Interface

- Namespace: Aras.Server.Core.Configurator
- Assemblies: Aras.Server.Core

```cs
public interface IExpressionTermFlyweightFactory : Aras.Server.Core.Configurator.ITermFlyweightFactory
```

Implements ITermFlyweightFactory

### Methods

```cs
public ExpressionTerm GetExpressionTerm(TermOperator termOperator, ITermOperand operandLeft, ITermOperand operandRight);
```

## INamedConstant Interface

- Namespace: Aras.Server.Core.Configurator
- Assemblies: Aras.Server.Core

```cs
public interface INamedConstant
```

### Properties

```cs
public string Id { get; set; };
public string Name { get; set; };
public Type ValueType { get; };
```

### Methods

```cs
public object GetValue();
public void SetValue(object value);
```

## IStringNotationConverter Interface

- Namespace: Aras.Server.Core.Configurator
- Assemblies: Aras.Server.Core

```cs
public interface IStringNotationConverter
```

### Methods

```cs
public string ConvertExpressionToStringNotation(ExpressionBase expression);
```

## ITerm Interface

- Namespace: Aras.Server.Core.Configurator
- Assemblies: Aras.Server.Core

```cs
public interface ITerm
```

### Properties

```cs
public ITermOperand OperandLeft { get; };
public ITermOperand OperandRight { get; };
public TermOperator Operator { get; };
```

## ITermFlyweightFactory Interface

- Namespace: Aras.Server.Core.Configurator
- Assemblies: Aras.Server.Core

```cs
public interface ITermFlyweightFactory
```

### Properties

```cs
public int Count { get; };
public IEnumerable<ITerm> TermEntities { get; };
```

### Methods

```cs
public void Clear();
public ITerm GetTerm(TermOperator termOperator, ITermOperand operandLeft, ITermOperand operandRight);
public bool RemoveTerm(ITerm term);
public bool RemoveTerm(TermOperator termOperator, ITermOperand operandLeft, ITermOperand operandRight);
```

## ITermOperand Interface

- Namespace: Aras.Server.Core.Configurator
- Assemblies: Aras.Server.Core

```cs
public interface ITermOperand : System.IEquatable<ITermOperand>
```

Implements [IEquatable\<ITermOperand>](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1)

### Properties

```cs
public TermOperandType OperandType { get; };
```

### Methods

```cs
public string GetId();
public object GetValue();
```

## NamedConstant\<T> Class

- Namespace: Aras.Server.Core.Configurator
- Assemblies: Aras.Server.Core

```cs
public class NamedConstant<T> : Aras.Server.Core.Configurator.Constant<T>, Aras.Server.Core.Configurator.INamedConstant
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → Constant\<T> → NamedConstant\<T>

Implements INamedConstant

### Constructors

```cs
public NamedConstant<T>(string id, string name);
```

### Properties

```cs
public string Id { get; set; };
public string Name { get; set; };
```

### Methods

```cs
public object GetValue();
public void SetValue(object value);
```

## ObservableList\<T> Class

- Namespace: Aras.Server.Core.Configurator
- Assemblies: Aras.Server.Core

```cs
public class ObservableList<T> : System.Collections.Generic.List<T>, System.Collections.Specialized.INotifyCollectionChanged
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [List\<T>](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1) → ObservableList\<T>

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute)

Implements [INotifyCollectionChanged](https://docs.microsoft.com/en-us/dotnet/api/system.collections.specialized.inotifycollectionchanged)

### Constructors

```cs
public ObservableList<T>();
public ObservableList<T>(int capacity);
public ObservableList<T>(IEnumerable<T> collection);
```

### Events

```cs
public event NotifyCollectionChangedEventHandler CollectionChanged;
```

### Properties

```cs
public T this[int index] { get; set; };
```

### Methods

```cs
public void Add(T item);
public void AddRange(IEnumerable<T> collection);
public void Clear();
public void Insert(int index, T item);
public void InsertRange(int index, IEnumerable<T> collection);
public bool Remove(T item);
public int RemoveAll(Predicate<T> match);
public void RemoveAt(int index);
public void RemoveRange(int index, int count);
```

## Rule Class

- Namespace: Aras.Server.Core.Configurator
- Assemblies: Aras.Server.Core

```cs
public class Rule
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → Rule

### Constructors

```cs
public Rule();
```

### Properties

```cs
public ExpressionBase Definition { get; set; };
public string Id { get; set; };
public string Name { get; set; };
```

## Scope Class

- Namespace: Aras.Server.Core.Configurator
- Assemblies: Aras.Server.Core

```cs
public class Scope
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → Scope

### Constructors

```cs
public Scope();
```

### Properties

```cs
public string Id { get; set; };
public string Name { get; set; };
public IList<Rule> RuleList { get; };
public IList<Variable> VariableList { get; };
```

## ScopeBuilderBase Class

- Namespace: Aras.Server.Core.Configurator
- Assemblies: Aras.Server.Core

```cs
public abstract class ScopeBuilderBase
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ScopeBuilderBase

### Properties

```cs
public IServerConnection IomConnection { get; };
public Item ScopeItem { get; set; };
```

### Methods

```cs
public abstract Scope BuildScope();
public abstract ArrayList GetCustomKey();
public abstract string[] GetGuidsItemDependsOn();
public abstract List<String> GetItemTypeNamesItemDependsOn();
public void Init(Item scopeItem, IServerConnection iomConnection);
```

## TermFlyweightFactory Class

- Namespace: Aras.Server.Core.Configurator
- Assemblies: Aras.Server.Core

```cs
public class TermFlyweightFactory : Aras.Server.Core.Configurator.ITermFlyweightFactory
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → TermFlyweightFactory

Implements ITermFlyweightFactory

### Properties

```cs
public int Count { get; };
public IEnumerable<ITerm> TermEntities { get; };
```

### Methods

```cs
public void Clear();
public ITerm GetTerm(TermOperator termOperator, ITermOperand operandLeft, ITermOperand operandRight);
public bool RemoveTerm(ITerm term);
public bool RemoveTerm(TermOperator termOperator, ITermOperand operandLeft, ITermOperand operandRight);
```

## TermOperandConstant\<T> Class

- Namespace: Aras.Server.Core.Configurator
- Assemblies: Aras.Server.Core

```cs
public class TermOperandConstant<T> : Aras.Server.Core.Configurator.ITermOperand
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → TermOperandConstant\<T>

Implements ITermOperand

### Constructors

```cs
public TermOperandConstant<T>(Constant<T> constant);
```

### Properties

```cs
public TermOperandType OperandType { get; };
```

### Methods

```cs
public bool Equals(ITermOperand other);
public int GetHashCode();
public string GetId();
public object GetValue();
```

## TermOperandNamedConstant Class

- Namespace: Aras.Server.Core.Configurator
- Assemblies: Aras.Server.Core

```cs
public class TermOperandNamedConstant : Aras.Server.Core.Configurator.ITermOperand
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → TermOperandNamedConstant

Implements ITermOperand

### Constructors

```cs
public TermOperandNamedConstant(string namedConstantId);
```

### Properties

```cs
public TermOperandType OperandType { get; };
```

### Methods

```cs
public bool Equals(ITermOperand other);
public int GetHashCode();
public string GetId();
public object GetValue();
```

## TermOperandType Enum

- Namespace: Aras.Server.Core.Configurator
- Assemblies: Aras.Server.Core

```cs
public enum TermOperandType
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum) → TermOperandType

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute), [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute), [FlagsAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.flagsattribute)

### Fields

```cs
{
  Constant = 1,
  NamedConstant = 2,
  Variable = 4,
}
```

## TermOperandVariable Class

- Namespace: Aras.Server.Core.Configurator
- Assemblies: Aras.Server.Core

```cs
public class TermOperandVariable : Aras.Server.Core.Configurator.ITermOperand
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → TermOperandVariable

Implements ITermOperand

### Constructors

```cs
public TermOperandVariable(string variableId);
```

### Properties

```cs
public TermOperandType OperandType { get; };
```

### Methods

```cs
public bool Equals(ITermOperand other);
public int GetHashCode();
public string GetId();
public object GetValue();
```

## TermOperator Enum

- Namespace: Aras.Server.Core.Configurator
- Assemblies: Aras.Server.Core

```cs
public enum TermOperator
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum) → TermOperator

Attributes [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute), [SuppressMessageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute), [FlagsAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.flagsattribute)

### Fields

```cs
{
  Equal = 1,
  GreaterThanOrEqual = 2,
  LessThanOrEqual = 4,
}
```

## Variable Class

- Namespace: Aras.Server.Core.Configurator
- Assemblies: Aras.Server.Core

```cs
public class Variable
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → Variable

### Constructors

```cs
public Variable(Nullable<DataType> dataType);
```

### Properties

```cs
public Nullable<DataType> DataType { get; };
public Enum Enum { get; set; };
public string Id { get; set; };
public string Name { get; set; };
```

# Aras.Server.Core.EnterpriseSearch

## DiscoveryPathParsingException Class

- Namespace: Aras.Server.Core.EnterpriseSearch
- Assemblies: Aras.Server.Core

```cs
public class DiscoveryPathParsingException : System.Exception
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → DiscoveryPathParsingException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public DiscoveryPathParsingException();
public DiscoveryPathParsingException(string message);
public DiscoveryPathParsingException(string message, Exception ex);
```

## InconsistentEsConfigException Class

- Namespace: Aras.Server.Core.EnterpriseSearch
- Assemblies: Aras.Server.Core

```cs
public class InconsistentEsConfigException : System.Exception
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InconsistentEsConfigException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public InconsistentEsConfigException();
public InconsistentEsConfigException(string message);
public InconsistentEsConfigException(string message, Exception ex);
```

# Aras.Server.Core.GraphNavigation

## KeyGetterBase Class

- Namespace: Aras.Server.Core.GraphNavigation
- Assemblies: Aras.Server.Core

```cs
public abstract class KeyGetterBase
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → KeyGetterBase

### Methods

```cs
public abstract IDictionary<String, String> GetKey(IList<Item> items);
```

## NodePropertiesGetterBase Class

- Namespace: Aras.Server.Core.GraphNavigation
- Assemblies: Aras.Server.Core

```cs
public abstract class NodePropertiesGetterBase
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → NodePropertiesGetterBase

### Methods

```cs
public abstract IDictionary<String, String> GetPropertyValues(IList<Item> items, IReadOnlyList<TypeProperty> properties, ItemTypeInfo itemType);
```

## PropertyGetterBase Class

- Namespace: Aras.Server.Core.GraphNavigation
- Assemblies: Aras.Server.Core

```cs
public abstract class PropertyGetterBase
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → PropertyGetterBase

### Methods

```cs
public static string GetItemIcon(Item item, ItemTypeInfo itemType);
public static string GetItemTypeName(Item item, ItemTypeInfo itemType);
public static string GetTypeOrAlias(Item item);
public abstract string GetValue(IList<Item> items, string propertyName, string valueTemplate, ItemTypeInfo itemType);
```

## TypeProperty Class

- Namespace: Aras.Server.Core.GraphNavigation
- Assemblies: Aras.Server.Core

```cs
public class TypeProperty
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → TypeProperty

### Properties

```cs
public string Name { get; };
public string ValueBuilderMethodId { get; };
public string ValueTemplate { get; };
```

### Methods

```cs
public IList<String> GetListOfBoundItemsProperties();
public string GetValue(IList<Item> items, ItemTypeInfo itemType);
```

# Aras.Server.Core.ObjectModel.ExceptionTypes

## BaseItemObjectException Class

- Namespace: Aras.Server.Core.ObjectModel.ExceptionTypes
- Assemblies: Aras.Server.Core

```cs
public class BaseItemObjectException : System.Exception
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → BaseItemObjectException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public BaseItemObjectException();
public BaseItemObjectException(string message);
public BaseItemObjectException(string message, Exception exception);
```

## InvalidExpressionException Class

- Namespace: Aras.Server.Core.ObjectModel.ExceptionTypes
- Assemblies: Aras.Server.Core

```cs
public class InvalidExpressionException : Aras.Server.Core.ObjectModel.ExceptionTypes.BaseItemObjectException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → BaseItemObjectException → InvalidExpressionException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public InvalidExpressionException();
public InvalidExpressionException(string message);
public InvalidExpressionException(string message, Exception exception);
```

## PropertyAlreadyExistsException Class

- Namespace: Aras.Server.Core.ObjectModel.ExceptionTypes
- Assemblies: Aras.Server.Core

```cs
public class PropertyAlreadyExistsException : Aras.Server.Core.ObjectModel.ExceptionTypes.BaseItemObjectException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → BaseItemObjectException → PropertyAlreadyExistsException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public PropertyAlreadyExistsException();
public PropertyAlreadyExistsException(string message);
public PropertyAlreadyExistsException(string message, Exception exception);
```

## PropertyIsNotNullableException Class

- Namespace: Aras.Server.Core.ObjectModel.ExceptionTypes
- Assemblies: Aras.Server.Core

```cs
public class PropertyIsNotNullableException : Aras.Server.Core.ObjectModel.ExceptionTypes.BaseItemObjectException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → BaseItemObjectException → PropertyIsNotNullableException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public PropertyIsNotNullableException();
public PropertyIsNotNullableException(string message);
public PropertyIsNotNullableException(string message, Exception exception);
```

## PropertyIsUnknownException Class

- Namespace: Aras.Server.Core.ObjectModel.ExceptionTypes
- Assemblies: Aras.Server.Core

```cs
public class PropertyIsUnknownException : Aras.Server.Core.ObjectModel.ExceptionTypes.BaseItemObjectException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → BaseItemObjectException → PropertyIsUnknownException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public PropertyIsUnknownException();
public PropertyIsUnknownException(string message);
public PropertyIsUnknownException(string message, Exception exception);
```

# Aras.Server.FileExchange

## FileExchangeServiceFactory Class

- Namespace: Aras.Server.FileExchange
- Assemblies: Aras.Server.Core

```cs
public class FileExchangeServiceFactory
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → FileExchangeServiceFactory

### Methods

```cs
public IFileExchangeService CreateExchangeService(string featureName);
```

## FileExchangeServiceProvider Enum

- Namespace: Aras.Server.FileExchange
- Assemblies: Aras.Server.Core

```cs
public enum FileExchangeServiceProvider
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum) → FileExchangeServiceProvider

### Fields

```cs
{
  SameService = 0,
}
```

# Aras.Server.Licensing

## FeatureHasNoLicensesException Class

- Namespace: Aras.Server.Licensing
- Assemblies: Aras.Server.Core

```cs
public class FeatureHasNoLicensesException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → FeatureHasNoLicensesException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public FeatureHasNoLicensesException();
public FeatureHasNoLicensesException(string faultMessage);
public FeatureHasNoLicensesException(string message, Exception innerException);
```

## FeatureLicenseDecryptException Class

- Namespace: Aras.Server.Licensing
- Assemblies: Aras.Server.Core

```cs
public class FeatureLicenseDecryptException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → FeatureLicenseDecryptException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public FeatureLicenseDecryptException();
public FeatureLicenseDecryptException(string faultString);
public FeatureLicenseDecryptException(string message, Exception innerException);
```

## FeatureLicenseIsNotUniqueException Class

- Namespace: Aras.Server.Licensing
- Assemblies: Aras.Server.Core

```cs
public class FeatureLicenseIsNotUniqueException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → FeatureLicenseIsNotUniqueException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public FeatureLicenseIsNotUniqueException();
public FeatureLicenseIsNotUniqueException(string faultMessage);
public FeatureLicenseIsNotUniqueException(string message, Exception innerException);
```

## FeatureLicenseValidationException Class

- Namespace: Aras.Server.Licensing
- Assemblies: Aras.Server.Core

```cs
public class FeatureLicenseValidationException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → FeatureLicenseValidationException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public FeatureLicenseValidationException();
public FeatureLicenseValidationException(string message);
public FeatureLicenseValidationException(string message, Exception innerException);
```

## FeatureLicenseVerificationException Class

- Namespace: Aras.Server.Licensing
- Assemblies: Aras.Server.Core

```cs
public class FeatureLicenseVerificationException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → FeatureLicenseVerificationException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public FeatureLicenseVerificationException();
public FeatureLicenseVerificationException(string faultMessage);
public FeatureLicenseVerificationException(string message, Exception innerException);
```

## FeatureNotFoundException Class

- Namespace: Aras.Server.Licensing
- Assemblies: Aras.Server.Core

```cs
public class FeatureNotFoundException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → FeatureNotFoundException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public FeatureNotFoundException();
public FeatureNotFoundException(string faultMessage);
public FeatureNotFoundException(string message, Exception innerException);
```

## FeatureTreeDecryptException Class

- Namespace: Aras.Server.Licensing
- Assemblies: Aras.Server.Core

```cs
public class FeatureTreeDecryptException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → FeatureTreeDecryptException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public FeatureTreeDecryptException();
public FeatureTreeDecryptException(string faultMessage);
public FeatureTreeDecryptException(string message, Exception innerException);
```

## LicenseWasNotConsumedException Class

- Namespace: Aras.Server.Licensing
- Assemblies: Aras.Server.Core

```cs
public class LicenseWasNotConsumedException : Aras.Server.Core.InnovatorServerException
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception) → InnovatorServerException → LicenseWasNotConsumedException

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Constructors

```cs
public LicenseWasNotConsumedException();
public LicenseWasNotConsumedException(string faultMessage);
public LicenseWasNotConsumedException(string message, Exception innerException);
```

# Aras.Server.Replication

## Queue Class

- Namespace: Aras.Server.Replication
- Assemblies: Aras.Server.Core

```cs
public class Queue
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → Queue

### Methods

```cs
public static void Process(XmlDocument inDom, ref XmlDocument outDom);
```

## QueueProcessingCycle Class

- Namespace: Aras.Server.Replication
- Assemblies: Aras.Server.Core

```cs
public class QueueProcessingCycle
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → QueueProcessingCycle

### Methods

```cs
public void ProcessManual(ref XmlDocument outDom);
```

# Aras.Server.Security

## Identity Class

- Namespace: Aras.Server.Security
- Assemblies: Aras.Server.Core

```cs
public class Identity
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → Identity

### Properties

```cs
public string Id { get; };
```

### Methods

```cs
public static Identity GetById(string id);
public static Identity GetByName(string name);
public static Identity GetByName(string name, ICachePublicAPI cache);
```

## Permissions Class

- Namespace: Aras.Server.Security
- Assemblies: Aras.Server.Core

```cs
public class Permissions
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → Permissions

Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute)

### Properties

```cs
public string AliasIdentitiesList { get; };
public Permissions Current { get; };
public string IdentitiesList { get; };
```

### Methods

```cs
public static string[] GetAncestorIdentityIds(IInnovatorDatabase innovatorDatabase, string[] identityIds);
public static string[] GetDescendantIdentityIds(IInnovatorDatabase innovatorDatabase, string[] identityIds);
public static string GetIdentitiesList(IInnovatorDatabase innovatorDatabase, string userId);
public static bool GrantIdentity(Identity identity);
public static bool RevokeIdentity(Identity identity);
```

# Aras.Server.SSVC

## AggregationData Class

- Namespace: Aras.Server.SSVC
- Assemblies: Aras.Server.Core

```cs
public class AggregationData
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → AggregationData

Attributes [DataContractAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.serialization.datacontractattribute)

### Constructors

```cs
public AggregationData();
```

### Fields

```cs
public XmlNode ItemNode;
```

### Properties

```cs
public Collection<FeedListItem> FeedList { get; set; };
public Collection<FileselectorItem> FileSelectors { get; set; };
```

## FeedListItem Class

- Namespace: Aras.Server.SSVC
- Assemblies: Aras.Server.Core

```cs
public class FeedListItem
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → FeedListItem

Attributes [DataContractAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.serialization.datacontractattribute)

### Constructors

```cs
public FeedListItem();
```

### Properties

```cs
public string FeedId { get; set; };
public string FeedType { get; set; };
```

## FileselectorItem Class

- Namespace: Aras.Server.SSVC
- Assemblies: Aras.Server.Core

```cs
public class FileselectorItem
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → FileselectorItem

Attributes [DataContractAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.serialization.datacontractattribute)

### Constructors

```cs
public FileselectorItem();
```

### Properties

```cs
public string FileSelectorId { get; set; };
public string FileSelectorType { get; set; };
```

## MarkupHolder Class

- Namespace: Aras.Server.SSVC
- Assemblies: Aras.Server.Core

```cs
public class MarkupHolder
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → MarkupHolder

### Constructors

```cs
public MarkupHolder();
```

### Fields

```cs
public XmlNode FileNode;
public string Reference;
```

### Properties

```cs
public string MarkupHolderConfigId { get; set; };
public string MarkupHolderId { get; set; };
public string MarkupHolderItemTypeName { get; set; };
public string MarkupHolderKeyedName { get; set; };
public string MarkupHolderVersion { get; set; };
```

# Aras.TDF.Base

## BaseContentGenerator Class

- Namespace: Aras.TDF.Base
- Assemblies: Aras.TDF.Base

```cs
public class BaseContentGenerator : Aras.TDF.Base.ContentGenerator
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ContentGenerator → BaseContentGenerator

### Constructors

```cs
public BaseContentGenerator(SchemaElementFactory factory);
```

### Methods

```cs
public void GenerateContent(DocumentSchemaElement targetElement, SchemaElementExecutionContext executionContext);
```

## BlockDocumentElement Class

- Namespace: Aras.TDF.Base
- Assemblies: Aras.TDF.Base

```cs
public class BlockDocumentElement : Aras.TDF.Base.ExternalDocumentElement
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → DocumentSchemaNode → DocumentSchemaElement → ExternalDocumentElement → BlockDocumentElement

### Constructors

```cs
public BlockDocumentElement(SchemaElementFactory factory, XmlNode nodeOrigin);
public BlockDocumentElement(SchemaElementFactory factory, XmlNode nodeOrigin, string externalBlockId);
```

### Properties

```cs
public string BlockId { get; set; };
public bool IsExternal { get; };
public TextDocumentElement TextContainer { get; set; };
```

### Methods

```cs
public void SetExternalBlock(string referenceBlockId);
```

## ContentGenerator Class

- Namespace: Aras.TDF.Base
- Assemblies: Aras.TDF.Base

```cs
public class ContentGenerator
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ContentGenerator

### Constructors

```cs
public ContentGenerator(SchemaElementFactory factory);
```

### Properties

```cs
public Dictionary<String, Object> GenerationParameters { get; };
```

### Methods

```cs
public void GenerateContent(DocumentSchemaElement targetElement, SchemaElementExecutionContext executionContext);
```

## ContentGeneratorController Class

- Namespace: Aras.TDF.Base
- Assemblies: Aras.TDF.Base

```cs
public class ContentGeneratorController
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ContentGeneratorController

### Constructors

```cs
public ContentGeneratorController(SchemaElementFactory factory, string methodId, string elementName, bool isContentDynamic);
public ContentGeneratorController(SchemaElementFactory factory, string methodId, string elementName, bool isContentDynamic, string generatorParameters);
```

### Properties

```cs
public string ElementName { get; };
public bool IsDynamic { get; };
```

### Methods

```cs
public void GenerateContent(DocumentSchemaElement targetElement);
public void GenerateContent(DocumentSchemaElement targetElement, SchemaElementExecutionContext executionContext);
```

## DocumentationUtilities Class

- Namespace: Aras.TDF.Base
- Assemblies: Aras.TDF.Base

```cs
public class DocumentationUtilities
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → DocumentationUtilities

### Fields

```cs
public const string ArasPrefix = @"aras";
public const string BlockIdAttribute = @"blockId";
public const string BlockReferenceName = @"aras:block";
public const string ConditionAttribute = @"aras:condition";
public const string FileLocalPrefix = @"../";
public const string ImageIdAttribute = @"imageId";
public const string ImageItemTypeName = @"tp_Image";
public const string ImageLocalPrefix = @"../Images/";
public const string ImageReferenceName = @"aras:image";
public const string ImageSrcAttribute = @"src";
public const string ItemReferenceName = @"aras:item";
public const string LinkAttributeName = @"link";
public const string LinkBlockAttribute = @"targetBlock";
public const string LinkElementAttribute = @"targetElement";
public const string LinkIdAttribute = @"linkId";
public const string LinkPathAttribute = @"path";
public const string LinkReferenceName = @"aras:link";
public const string LinkTypeAttribute = @"linktype";
public const string LinkUrlAttribute = @"url";
public const string ListTypeAttribute = @"type";
public const string LocalhostUrlPart = @"//localhost/";
public const string MergeMatrixAttribute = @"MergeMatrix";
public const string ReferenceAttribute = @"ref-id";
public const string ReferenceTypeAttribute = @"by-reference";
public const string ResourceDirectoryName = @"Resources";
public const string ResourcePathAttribute = @"ResourcePath";
public const string UidAttribute = @"aras:id";
public const string UrlSeparator = @"/";
public const string VaultPrefix = @"vault:///?fileId=";
```

### Methods

```cs
public static void CopyAttributes(XmlNode sourceNode, XmlNode targetNode, bool replaceExisting);
public static XmlNamespaceManager CreateNamespaceManager(XmlDocument contentDocument);
public static string ExtractFileIdFromVaultUrl(string targetUrl);
public static bool IsDefaultNamespaceAttribute(XmlAttribute elementAttribute, XmlNamespaceManager nsManager);
public static bool IsLocalUrl(string targetUrl);
public static bool IsNamespaceAttribute(XmlAttribute elementAttribute);
public static bool IsVaultUrl(string targetUrl);
public static string NewGuid();
public static void RemoveDocumentAttributesByPrefix(XmlDocument targetDocument, string attributePrefix, XmlNamespaceManager nsManager);
public static void RemoveNodeAttributesByPrefix(XmlNode targetNode, string attributePrefix, XmlNamespaceManager namespaceManager);
```

## DocumentSchemaElement Class

- Namespace: Aras.TDF.Base
- Assemblies: Aras.TDF.Base

```cs
public class DocumentSchemaElement : Aras.TDF.Base.DocumentSchemaNode
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → DocumentSchemaNode → DocumentSchemaElement

### Constructors

```cs
public DocumentSchemaElement(SchemaElementFactory factory, XmlNode elementOrigin);
```

### Properties

```cs
public string Condition { get; set; };
public ElementContentType ContentType { get; };
public bool IsBlocked { get; };
public bool IsEmpty { get; };
public string Uid { get; };
```

### Methods

```cs
public int AddChild(DocumentSchemaNode targetElement);
public void ClearChilds();
public string GetAttribute(string attributeName);
public int InsertChild(DocumentSchemaNode targetElement, int insertPosition);
public void OnChange();
public void RemoveAttribute(string attributeName);
public void RemoveChild(DocumentSchemaNode schemaNode);
public void SetAttribute(string attributeName, string attributeValue);
```

## DocumentSchemaNode Class

- Namespace: Aras.TDF.Base
- Assemblies: Aras.TDF.Base

```cs
public abstract class DocumentSchemaNode
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → DocumentSchemaNode

### Properties

```cs
public IList<DocumentSchemaNode> Childs { get; };
public string Id { get; };
public string NodeName { get; };
public XmlNode Origin { get; };
public DocumentSchemaElement Parent { get; set; };
public SchemaNodeDataTypes SchemaType { get; };
```

### Methods

```cs
public DocumentSchemaNode Clone();
public IEnumerable<DocumentSchemaNode> GetAllChildren();
```

## DocumentTextNode Class

- Namespace: Aras.TDF.Base
- Assemblies: Aras.TDF.Base

```cs
public class DocumentTextNode : Aras.TDF.Base.DocumentSchemaNode
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → DocumentSchemaNode → DocumentTextNode

### Constructors

```cs
public DocumentTextNode(SchemaElementFactory factory, XmlNode nodeOrigin);
```

### Properties

```cs
public string Text { get; set; };
```

## ElementContentType Enum

- Namespace: Aras.TDF.Base
- Assemblies: Aras.TDF.Base

```cs
public enum ElementContentType
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum) → ElementContentType

### Fields

```cs
{
  Common = 0,
  Static = 1,
  Dynamic = 2,
}
```

## ExternalDocumentElement Class

- Namespace: Aras.TDF.Base
- Assemblies: Aras.TDF.Base

```cs
public abstract class ExternalDocumentElement : Aras.TDF.Base.DocumentSchemaElement
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → DocumentSchemaNode → DocumentSchemaElement → ExternalDocumentElement

### Properties

```cs
public bool IsBlocked { get; };
public string ReferenceId { get; };
```

### Methods

```cs
public string GetExternalAttribute(string attributeName);
public string GetReferenceProperty(string propertyName);
public void RemoveExternalAttribute(string attributeName);
public void RemoveReference();
public void SetExternalAttribute(string attributeName, string attributeValue);
public void SetReferenceProperty(string propertyName, string propertyValue);
```

## ImageDocumentElement Class

- Namespace: Aras.TDF.Base
- Assemblies: Aras.TDF.Base

```cs
public class ImageDocumentElement : Aras.TDF.Base.ExternalDocumentElement
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → DocumentSchemaNode → DocumentSchemaElement → ExternalDocumentElement → ImageDocumentElement

### Constructors

```cs
public ImageDocumentElement(SchemaElementFactory factory, XmlNode elementOrigin);
```

### Properties

```cs
public string ImageId { get; set; };
public bool IsEmpty { get; };
public string Src { get; set; };
```

### Methods

```cs
public void SetImage(Item imageItem);
```

## ItemDocumentElement Class

- Namespace: Aras.TDF.Base
- Assemblies: Aras.TDF.Base

```cs
public class ItemDocumentElement : Aras.TDF.Base.ExternalDocumentElement
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → DocumentSchemaNode → DocumentSchemaElement → ExternalDocumentElement → ItemDocumentElement

### Constructors

```cs
public ItemDocumentElement(SchemaElementFactory factory, XmlNode elementOrigin);
```

### Properties

```cs
public bool IsEmpty { get; };
public string ItemId { get; };
public string ItemType { get; };
public string ItemTypeId { get; };
```

### Methods

```cs
public string GetItemProperty(string propertyName);
public string GetItemProperty(string propertyName, string defaultValue);
public void SetItem(Item referenceItem);
```

## LinkTypes Enum

- Namespace: Aras.TDF.Base
- Assemblies: Aras.TDF.Base

```cs
public enum LinkTypes
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum) → LinkTypes

Attributes [FlagsAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.flagsattribute)

### Fields

```cs
{
  None = 0,
  ExternalDocument = 1,
  InternalElement = 2,
  Url = 3,
}
```

## ListDocumentElement Class

- Namespace: Aras.TDF.Base
- Assemblies: Aras.TDF.Base

```cs
public class ListDocumentElement : Aras.TDF.Base.DocumentSchemaElement
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → DocumentSchemaNode → DocumentSchemaElement → ListDocumentElement

### Constructors

```cs
public ListDocumentElement(SchemaElementFactory factory, XmlNode elementOrigin);
public ListDocumentElement(SchemaElementFactory factory, XmlNode elementOrigin, int requiredItemsCount);
```

### Properties

```cs
public int ItemCount { get; };
public IList<ListItemDocumentElement> Items { get; };
public string ListType { get; set; };
```

### Methods

```cs
public void AddItem();
public void AddItem(int itemIndex);
public void ClearChilds();
public void OnChange();
public void RegisterItem(DocumentSchemaElement targetElement);
public void RemoveItem();
public void RemoveItem(int itemIndex);
public void UnregisterItem(DocumentSchemaElement targetElement);
```

## ListItemDocumentElement Class

- Namespace: Aras.TDF.Base
- Assemblies: Aras.TDF.Base

```cs
public class ListItemDocumentElement : Aras.TDF.Base.DocumentSchemaElement
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → DocumentSchemaNode → DocumentSchemaElement → ListItemDocumentElement

### Constructors

```cs
public ListItemDocumentElement(SchemaElementFactory factory, XmlNode elementOrigin);
```

### Properties

```cs
public int Index { get; set; };
public ListDocumentElement List { get; set; };
public DocumentSchemaElement Parent { get; set; };
```

## ListTypes Class

- Namespace: Aras.TDF.Base
- Assemblies: Aras.TDF.Base

```cs
public abstract class ListTypes
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ListTypes

### Fields

```cs
public const string Alpha = @"alpha";
public const string Bullet = @"bullet";
public const string Numeric = @"numeric";
```

## MergeDirection Enum

- Namespace: Aras.TDF.Base
- Assemblies: Aras.TDF.Base

```cs
public enum MergeDirection
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum) → MergeDirection

### Fields

```cs
{
  Up = 0,
  Right = 1,
  Down = 2,
  Left = 3,
}
```

## SchemaElementExecutionContext Class

- Namespace: Aras.TDF.Base
- Assemblies: Aras.TDF.Base

```cs
public class SchemaElementExecutionContext
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → SchemaElementExecutionContext

### Constructors

```cs
public SchemaElementExecutionContext(string documentId);
public SchemaElementExecutionContext(string documentId, string documentItemType);
public SchemaElementExecutionContext(string documentId, string documentItemType, string contentBuilderMethod);
```

### Properties

```cs
public string ContentBuilderMethod { get; };
public string DocumentId { get; };
public string DocumentItemType { get; };
```

## SchemaElementFactory Class

- Namespace: Aras.TDF.Base
- Assemblies: Aras.TDF.Base

```cs
public class SchemaElementFactory
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → SchemaElementFactory

### Constructors

```cs
public SchemaElementFactory(Innovator innovatorInstance, string schemaId);
public SchemaElementFactory(IServerConnection serverConnection, string schemaId);
public SchemaElementFactory(Innovator innovatorInstance, string schemaId, SchemaElementExecutionContext executionContext);
public SchemaElementFactory(IServerConnection serverConnection, string schemaId, SchemaElementExecutionContext executionContext);
```

### Properties

```cs
public bool CustomContentEnabled { get; set; };
public string DefaultLanguageCode { get; set; };
public Innovator InnovatorInstance { get; };
public bool IsInitialized { get; };
public JavaScriptSerializer JSONSerializer { get; };
public Evaluator MethodEvaluator { get; };
public string SchemaId { get; };
public XmlSchemaValidatorHelper ValidationHelper { get; };
```

### Methods

```cs
public void AddReference(XmlNode referenceNode);
public void AddReference(string referenceXml);
public XmlNode ConstructElementOrigin(string elementName);
public XmlNode CreateNewReferenceNode(SchemaNodeDataTypes schemaType);
public XmlNode CreateNewReferenceNode(SchemaNodeDataTypes schemaType, string referenceId);
public DocumentSchemaNode CreateTextNode();
public DocumentSchemaNode CreateTextNode(XmlNode originNode);
public string ExportElementsToXml(IList<DocumentSchemaNode> elementsList);
public string ExportElementToXml(DocumentSchemaNode targetElement);
public void GenerateBaseContent(DocumentSchemaElement targetElement);
public void GenerateCustomContent(DocumentSchemaElement targetElement);
public XmlNode GetDynamicContent(DocumentSchemaNode schemaNode);
public ElementContentType GetElementContentType(DocumentSchemaNode schemaNode);
public static string GetElementReferenceNodeName(SchemaNodeDataTypes schemaType);
public SchemaNodeDataTypes GetElementTypeByNodeName(string nodeName);
public string[] GetExpectedChildNames(DocumentSchemaElement targetElement);
public string[] GetExpectedChildNames(XmlNode targetNode);
public string[] GetExpectedChildNames(DocumentSchemaElement targetElement, SchemaNodeDataTypes schemaType);
public string[] GetExpectedChildNames(XmlNode targetNode, SchemaNodeDataTypes schemaType);
public XmlNode GetExternalBlockReferenceNode(string referenceBlockId);
public XmlNode GetReferenceNodeByAttribute(string attributeName, string attributeValue);
public XmlNode GetReferenceNodeById(string referenceId);
public bool IsCustomGeneratorExists(DocumentSchemaNode targetElement);
public bool IsDynamicGeneratorExists(string elementName);
public bool IsDynamicGeneratorExists(DocumentSchemaNode targetNode);
public DocumentSchemaNode NewBlock();
public DocumentSchemaNode NewBlock(string elementName);
public DocumentSchemaNode NewBlock(string elementName, string externalBlockId);
public DocumentSchemaNode NewElement(string elementName);
public DocumentSchemaNode NewElement(XmlNode originNode);
public DocumentSchemaNode NewList();
public DocumentSchemaNode NewList(string elementName);
public DocumentSchemaNode NewList(string elementName, int itemCount);
public DocumentSchemaNode NewTable();
public DocumentSchemaNode NewTable(string elementName);
public DocumentSchemaNode NewTable(string elementName, int rowCount, int cellCount);
public DocumentSchemaNode NewText();
public DocumentSchemaNode NewText(string elementName);
public DocumentSchemaNode NewText(string elementName, string initialText);
public DocumentSchemaNode ParseDocument(XmlDocument targetDocument);
public DocumentSchemaNode ParseElement(XmlNode originNode);
public DocumentSchemaNode ParseElement(string xmlContent);
public Dictionary<String, XmlNode> SearchGeneratedContentNodesRecursively(DocumentSchemaNode targetElement);
public Dictionary<String, XmlNode> SearchGeneratedContentNodesRecursively(DocumentSchemaNode targetElement, Dictionary<String, XmlNode> targetDictionary);
public Dictionary<String, XmlNode> SearchReferenceNodesRecursively(DocumentSchemaNode targetElement);
public Dictionary<String, XmlNode> SearchReferenceNodesRecursively(DocumentSchemaNode targetElement, Dictionary<String, XmlNode> targetDictionary);
public XmlNode StringToXmlNode(string nodeXml);
```

## SchemaNodeDataTypes Enum

- Namespace: Aras.TDF.Base
- Assemblies: Aras.TDF.Base

```cs
public enum SchemaNodeDataTypes
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum) → SchemaNodeDataTypes

Attributes [FlagsAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.flagsattribute)

### Fields

```cs
{
  None = 0,
  SystemElement = 1,
  InteractiveElement = 2,
  Text = 4,
  String = 8,
  Block = 16,
  Mixed = 32,
  List = 64,
  ListItem = 128,
  Image = 256,
  Item = 512,
  Table = 1024,
  TableRow = 2048,
  TableCell = 4096,
}
```

## StringDocumentElement Class

- Namespace: Aras.TDF.Base
- Assemblies: Aras.TDF.Base

```cs
public class StringDocumentElement : Aras.TDF.Base.ExternalDocumentElement
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → DocumentSchemaNode → DocumentSchemaElement → ExternalDocumentElement → StringDocumentElement

### Constructors

```cs
public StringDocumentElement(SchemaElementFactory factory, XmlNode nodeOrigin);
```

### Properties

```cs
public int Index { get; set; };
public bool IsLink { get; };
public int Length { get; };
public LinkTypes LinkType { get; };
public DocumentSchemaElement Parent { get; set; };
public string Text { get; set; };
public TextDocumentElement TextContainer { get; set; };
```

### Methods

```cs
public void RemoveAllStyles();
public void RemoveLink();
public void RemoveStyle(string textStyle);
public void SetLink(string targetUrl);
public void SetLink(LinkTypes requiredLinkType, string linkData);
public void SetLink(string targetDocumentId, string targetElementId);
public void SetStyle(string textStyle);
public void SetStyle(string textStyle, int startRange, int endRange);
```

## TableCellDocumentElement Class

- Namespace: Aras.TDF.Base
- Assemblies: Aras.TDF.Base

```cs
public class TableCellDocumentElement : Aras.TDF.Base.DocumentSchemaElement
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → DocumentSchemaNode → DocumentSchemaElement → TableCellDocumentElement

### Constructors

```cs
public TableCellDocumentElement(SchemaElementFactory factory, XmlNode elementOrigin);
```

### Properties

```cs
public int Index { get; set; };
public TableCellMergeInfo MergeInfo { get; set; };
public DocumentSchemaElement Parent { get; set; };
public TableRowDocumentElement Row { get; set; };
```

### Methods

```cs
public static int CalculateMergeId(TableRowDocumentElement rowElement, TableCellDocumentElement cellElement);
public bool IsMergeOrigin();
```

## TableCellMergeInfo Class

- Namespace: Aras.TDF.Base
- Assemblies: Aras.TDF.Base

```cs
public class TableCellMergeInfo
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → TableCellMergeInfo

### Constructors

```cs
public TableCellMergeInfo();
public TableCellMergeInfo(int widthValue, int heightValue, int mergeId);
```

### Properties

```cs
public int Height { get; set; };
public int Id { get; set; };
public int Width { get; set; };
```

## TableDocumentElement Class

- Namespace: Aras.TDF.Base
- Assemblies: Aras.TDF.Base

```cs
public class TableDocumentElement : Aras.TDF.Base.DocumentSchemaElement
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → DocumentSchemaNode → DocumentSchemaElement → TableDocumentElement

### Constructors

```cs
public TableDocumentElement(SchemaElementFactory factory, XmlNode elementOrigin);
public TableDocumentElement(SchemaElementFactory factory, XmlNode elementOrigin, int requiredRowCount, int requiredCellCount);
```

### Properties

```cs
public int CellCount { get; };
public int RowCount { get; };
public IList<TableRowDocumentElement> Rows { get; };
```

### Methods

```cs
public void AddColumn();
public void AddColumn(int columnIndex);
public void AddRow();
public void AddRow(int rowIndex);
public void ClearChilds();
public TableCellDocumentElement GetCell(int rowIndex, int cellIndex);
public void MergeCells(TableCellDocumentElement sourceCell, int mergeDirection);
public void MergeCells(TableCellDocumentElement sourceCell, MergeDirection mergeDirection);
public void MergeCells(int rowIndex, int cellIndex, MergeDirection mergeDirection);
public void MergeCells(int rowIndex, int cellIndex, int mergeDirection);
public void OnChange();
public void RegisterRow(DocumentSchemaElement targetElement);
public void RemoveChild(DocumentSchemaNode schemaNode);
public void RemoveColumn();
public void RemoveColumn(int columnIndex);
public void RemoveRow();
public void RemoveRow(int rowIndex);
public void UnmergeCells(TableCellDocumentElement sourceCell);
public void UnmergeCells(int rowIndex, int cellIndex);
public void UnregisterRow(DocumentSchemaElement targetElement);
```

## TableRowDocumentElement Class

- Namespace: Aras.TDF.Base
- Assemblies: Aras.TDF.Base

```cs
public class TableRowDocumentElement : Aras.TDF.Base.DocumentSchemaElement
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → DocumentSchemaNode → DocumentSchemaElement → TableRowDocumentElement

### Constructors

```cs
public TableRowDocumentElement(SchemaElementFactory factory, XmlNode elementOrigin);
```

### Properties

```cs
public int CellCount { get; };
public IList<TableCellDocumentElement> Cells { get; };
public int Index { get; set; };
public DocumentSchemaElement Parent { get; set; };
public TableDocumentElement Table { get; set; };
```

### Methods

```cs
public void ClearChilds();
public bool IsValid();
public void RegisterCell(DocumentSchemaElement targetElement);
public void UnregisterCell(DocumentSchemaElement targetElement);
```

## TextDocumentElement Class

- Namespace: Aras.TDF.Base
- Assemblies: Aras.TDF.Base

```cs
public class TextDocumentElement : Aras.TDF.Base.DocumentSchemaElement
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → DocumentSchemaNode → DocumentSchemaElement → TextDocumentElement

### Constructors

```cs
public TextDocumentElement(SchemaElementFactory factory, XmlNode elementOrigin);
public TextDocumentElement(SchemaElementFactory factory, XmlNode elementOrigin, string initialText);
```

### Properties

```cs
public int Length { get; };
public int StringCount { get; };
public IList<StringDocumentElement> Strings { get; };
public string Text { get; set; };
```

### Methods

```cs
public void AddString(string textContent);
public void AddString(string textContent, string textStyle);
public void AddString(string textContent, int itemIndex);
public void AddString(string textContent, int itemIndex, string textStyle);
public void ClearChilds();
public void OnChange();
public void RegisterString(DocumentSchemaElement targetElement);
public void RemoveString();
public void RemoveString(int itemIndex);
```

## TextStyles Class

- Namespace: Aras.TDF.Base
- Assemblies: Aras.TDF.Base

```cs
public abstract class TextStyles
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → TextStyles

### Fields

```cs
public const string Bold = @"bold";
public const string Italic = @"italic";
public const string Strikeout = @"strike";
public const string Sub = @"sub";
public const string Sup = @"sup";
public const string Underline = @"under";
```

## XmlSchemaAttributeExtended Class

- Namespace: Aras.TDF.Base
- Assemblies: Aras.TDF.Base

```cs
public class XmlSchemaAttributeExtended
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → XmlSchemaAttributeExtended

### Constructors

```cs
public XmlSchemaAttributeExtended(XmlSchemaAttribute attr);
```

### Properties

```cs
public string Default { get; };
public string Fixed { get; };
public string Name { get; };
public IList<String> Restriction { get; };
public XmlTokenizedType TokenizedType { get; };
public string Use { get; };
```

## XmlSchemaValidatorHelper Class

- Namespace: Aras.TDF.Base
- Assemblies: Aras.TDF.Base

```cs
public class XmlSchemaValidatorHelper
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → XmlSchemaValidatorHelper

### Properties

```cs
public XmlNamespaceManager XmlNamespaceManager { get; set; };
```

### Methods

```cs
public IList<XmlSchemaAttributeExtended> GetNodeAttributesExByNodeName(XmlQualifiedName nodeName);
public IList<XmlSchemaElement> GetSchemaElementsByType(SchemaNodeDataTypes schemaType);
public XmlQualifiedName GetXmlQualifiedNameByNodeName(string nodeNameWithPrefix);
public XmlSchemaElement GetXmlSchemaElementByName(XmlQualifiedName nodeName);
public XmlSchemaElement GetXmlSchemaElementByName(string nodeNameWithPrefix);
public SchemaNodeDataTypes GetXmlSchemaTypeByNodeName(XmlQualifiedName nodeName);
public SchemaNodeDataTypes GetXmlSchemaTypeByNodeName(string nodeNameWithPrefix);
public bool IsSchemaContains(string nodeNameWithPrefix);
```

# Aras.Workflow

## ActivityAssignment Class

- Namespace: Aras.Workflow
- Assemblies: Aras.Server.Core

```cs
public class ActivityAssignment
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ActivityAssignment

### Properties

```cs
public string Id { get; };
public string Path { get; };
```

## IOnActivateServerMethod Interface

- Namespace: Aras.Workflow
- Assemblies: Aras.Server.Core

```cs
public interface IOnActivateServerMethod
```

### Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnActivateEventArgs eventData, XmlDocument outDom);
```

## IOnAssignServerMethod Interface

- Namespace: Aras.Workflow
- Assemblies: Aras.Server.Core

```cs
public interface IOnAssignServerMethod
```

### Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnAssignEventArgs eventData, XmlDocument outDom);
```

## IOnCloseServerMethod Interface

- Namespace: Aras.Workflow
- Assemblies: Aras.Server.Core

```cs
public interface IOnCloseServerMethod
```

### Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnCloseEventArgs eventData, XmlDocument outDom);
```

## IOnDelegateServerMethod Interface

- Namespace: Aras.Workflow
- Assemblies: Aras.Server.Core

```cs
public interface IOnDelegateServerMethod
```

### Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnDelegateEventArgs eventData, XmlDocument outDom);
```

## IOnDueServerMethod Interface

- Namespace: Aras.Workflow
- Assemblies: Aras.Server.Core

```cs
public interface IOnDueServerMethod
```

### Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnDueEventArgs eventData, XmlDocument outDom);
```

## IOnEscalateServerMethod Interface

- Namespace: Aras.Workflow
- Assemblies: Aras.Server.Core

```cs
public interface IOnEscalateServerMethod
```

### Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnEscalateEventArgs eventData, XmlDocument outDom);
```

## IOnRefuseServerMethod Interface

- Namespace: Aras.Workflow
- Assemblies: Aras.Server.Core

```cs
public interface IOnRefuseServerMethod
```

### Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnRefuseEventArgs eventData, XmlDocument outDom);
```

## IOnRemindServerMethod Interface

- Namespace: Aras.Workflow
- Assemblies: Aras.Server.Core

```cs
public interface IOnRemindServerMethod
```

### Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnRemindEventArgs eventData, XmlDocument outDom);
```

## IOnVoteServerMethod Interface

- Namespace: Aras.Workflow
- Assemblies: Aras.Server.Core

```cs
public interface IOnVoteServerMethod
```

### Methods

```cs
public void FNCMethod(IServerConnection innovatorObjectArg, XmlDocument inDom, OnVoteEventArgs eventData, XmlDocument outDom);
```

## OnActivateEventArgs Class

- Namespace: Aras.Workflow
- Assemblies: Aras.Server.Core

```cs
public class OnActivateEventArgs : Aras.Workflow.WorkflowEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → WorkflowEventArgs → OnActivateEventArgs

## OnAssignEventArgs Class

- Namespace: Aras.Workflow
- Assemblies: Aras.Server.Core

```cs
public class OnAssignEventArgs : Aras.Workflow.WorkflowEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → WorkflowEventArgs → OnAssignEventArgs

## OnCloseEventArgs Class

- Namespace: Aras.Workflow
- Assemblies: Aras.Server.Core

```cs
public class OnCloseEventArgs : Aras.Workflow.WorkflowEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → WorkflowEventArgs → OnCloseEventArgs

### Properties

```cs
public ActivityAssignment CurrentAssignment { get; };
```

## OnDelegateEventArgs Class

- Namespace: Aras.Workflow
- Assemblies: Aras.Server.Core

```cs
public class OnDelegateEventArgs : Aras.Workflow.WorkflowEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → WorkflowEventArgs → OnDelegateEventArgs

### Properties

```cs
public ActivityAssignment CurrentAssignment { get; };
public ActivityAssignment NewAssignment { get; };
```

## OnDueEventArgs Class

- Namespace: Aras.Workflow
- Assemblies: Aras.Server.Core

```cs
public class OnDueEventArgs : Aras.Workflow.WorkflowEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → WorkflowEventArgs → OnDueEventArgs

### Properties

```cs
public ActivityAssignment CurrentAssignment { get; };
```

## OnEscalateEventArgs Class

- Namespace: Aras.Workflow
- Assemblies: Aras.Server.Core

```cs
public class OnEscalateEventArgs : Aras.Workflow.OnDelegateEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → WorkflowEventArgs → OnDelegateEventArgs → OnEscalateEventArgs

## OnRefuseEventArgs Class

- Namespace: Aras.Workflow
- Assemblies: Aras.Server.Core

```cs
public class OnRefuseEventArgs : Aras.Workflow.OnDelegateEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → WorkflowEventArgs → OnDelegateEventArgs → OnRefuseEventArgs

## OnRemindEventArgs Class

- Namespace: Aras.Workflow
- Assemblies: Aras.Server.Core

```cs
public class OnRemindEventArgs : Aras.Workflow.WorkflowEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → WorkflowEventArgs → OnRemindEventArgs

### Properties

```cs
public ActivityAssignment CurrentAssignment { get; };
```

## OnVoteEventArgs Class

- Namespace: Aras.Workflow
- Assemblies: Aras.Server.Core

```cs
public class OnVoteEventArgs : Aras.Workflow.WorkflowEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → WorkflowEventArgs → OnVoteEventArgs

### Properties

```cs
public ActivityAssignment CurrentAssignment { get; };
public IList<WorkflowProcessPath> VotePaths { get; };
```

## WorkflowEventArgs Class

- Namespace: Aras.Workflow
- Assemblies: Aras.Server.Core

```cs
public class WorkflowEventArgs
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → WorkflowEventArgs

## WorkflowProcessPath Class

- Namespace: Aras.Workflow
- Assemblies: Aras.Server.Core

```cs
public class WorkflowProcessPath
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → WorkflowProcessPath

### Properties

```cs
public string Name { get; };
```

# Enums

## LicenseType Enum

- Namespace: Enums
- Assemblies: Aras.Server.Core

```cs
public enum LicenseType
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum) → LicenseType

### Fields

```cs
{
  Unlimited = 0,
  Verified = 1,
}
```
# ConversionConfigurationManager Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ConversionConfigurationManager

```cs
public class ConversionConfigurationManager
{

  // Methods
  public Configuration GetConverterConfiguration();
  public static ConversionConfigurationManager GetInstance();
}
```

# ConversionContext Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ConversionContext

```cs
public class ConversionContext
{
  // Constructors
  public ConversionContext(IServerConnection connection, IConversionTask conversionTask, string conversionTempFolder);

  // Properties
  public IServerConnection Connection { get; }
  public IConversionTask ConversionTask { get; }
  public string ConversionTempFolder { get; }
}
```

# FileConversionResult Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → FileConversionResult

```cs
public class FileConversionResult
{
  // Constructors
  public FileConversionResult();
  public FileConversionResult(string fileID, string kind);

  // Properties
  public string FileID { get; set; }
  public string Kind { get; set; }
}
```

# IConversionTask Interface

```cs
public interface IConversionTask
{

  // Properties
  public string FileID { get; }
  public string UserData { get; }
}
```

# IConverter Interface

Implements [IDisposable](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable)

```cs
public interface IConverter : System.IDisposable
{

  // Methods
  public IList<FileConversionResult> Convert(ConversionContext context);
}
```

# VaultFileConverter Class

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → VaultFileConverter

Implements IConverter

```cs
public abstract class VaultFileConverter : Aras.ConversionFramework.Converter.IConverter
{

  // Methods
  public IList<FileConversionResult> Convert(ConversionContext context);
  public void Dispose();
}
```
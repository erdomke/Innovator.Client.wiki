# ConversionConfigurationManager Class

```cs
public class ConversionConfigurationManager
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ConversionConfigurationManager

## Methods

```cs
public Configuration GetConverterConfiguration();
public static ConversionConfigurationManager GetInstance();
```

# ConversionContext Class

```cs
public class ConversionContext
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ConversionContext

## Constructors

```cs
public ConversionContext(IServerConnection connection, IConversionTask conversionTask, string conversionTempFolder);
```

## Properties

```cs
public IServerConnection Connection { get; };
public IConversionTask ConversionTask { get; };
public string ConversionTempFolder { get; };
```

# FileConversionResult Class

```cs
public class FileConversionResult
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → FileConversionResult

## Constructors

```cs
public FileConversionResult();
public FileConversionResult(string fileID, string kind);
```

## Properties

```cs
public string FileID { get; set; };
public string Kind { get; set; };
```

# IConversionTask Interface

```cs
public interface IConversionTask
```

## Properties

```cs
public string FileID { get; };
public string UserData { get; };
```

# IConverter Interface

```cs
public interface IConverter : System.IDisposable
```

Implements [IDisposable](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable)

## Methods

```cs
public IList<FileConversionResult> Convert(ConversionContext context);
```

# VaultFileConverter Class

```cs
public abstract class VaultFileConverter : Aras.ConversionFramework.Converter.IConverter
```

Inheritance [object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → VaultFileConverter

Implements IConverter

## Methods

```cs
public IList<FileConversionResult> Convert(ConversionContext context);
public void Dispose();
```


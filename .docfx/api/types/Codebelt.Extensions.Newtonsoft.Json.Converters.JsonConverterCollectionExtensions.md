---
uid: Codebelt.Extensions.Newtonsoft.Json.Converters.JsonConverterCollectionExtensions
example:
- *content
---

The `JsonConverterCollectionExtensions` class provides extension methods for registering a comprehensive set of JSON converters for enums, exceptions, transient faults, and diagnostic types. Without these converters, enum values serialize as numeric codes, exceptions lose diagnostic context, and framework-specific types produce verbose or incorrect JSON unsuitable for REST APIs and observability pipelines.

Register the flags converter before the general enum converter so it handles flagged values first. This example writes a status as a string and permissions as an array:

```csharp
using System;
using Codebelt.Extensions.Newtonsoft.Json.Converters;
using Cuemon.Diagnostics;
using Newtonsoft.Json;
using Newtonsoft.Json.Serialization;

namespace Examples;

public enum Status { Active, Inactive, Pending }

[Flags]
public enum Permissions { Read = 1, Write = 2, Execute = 4 }

public class EnumConvertersProgram
{
    public static void Main()
    {
        var settings = new JsonSerializerSettings();
        
        // Register enum and flags converters
        var namingStrategy = new CamelCaseNamingStrategy();
        settings.Converters.AddStringFlagsEnumConverter(namingStrategy);
        settings.Converters.AddStringEnumConverter();
        
        // Register exception descriptor converter for structured error handling
        settings.Converters.AddExceptionDescriptorConverterOf<ExceptionDescriptor>(
            setup => setup.SensitivityDetails = FaultSensitivityDetails.StackTrace | FaultSensitivityDetails.Data
        );

        // Serialize data with enum and flags values
        var status = Status.Active;
        var permissions = Permissions.Read | Permissions.Write;
        var data = new { status, permissions };
        
        // Output shows enums as readable strings and flags as arrays
        var json = JsonConvert.SerializeObject(data, settings);
        Console.WriteLine($"Serialized: {json}");
        // Output: {"status":"Active","permissions":["read","write"]}
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="b0d34fb38c04927d467fcf86"><a href="~/run-actions/b0d34fb38c04927d467fcf86/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/b0d34fb38c04927d467fcf86/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

### Adding Exception Converters

Register converters for ordinary and transient fault exceptions in the settings collection. This example serializes an ordinary exception; stack trace and data are included only when present and enabled:

```csharp
using System;
using Codebelt.Extensions.Newtonsoft.Json.Converters;
using Cuemon.Diagnostics;
using Newtonsoft.Json;

namespace MyApplication
{
    public class ExceptionConvertersProgram
    {
        public static void Main()
        {
            var settings = new JsonSerializerSettings();
            
            // Add exception converter with stack trace and data
            settings.Converters.AddExceptionConverter(includeStackTrace: true, includeData: true);

            // Add transient fault exception converter
            settings.Converters.AddTransientFaultExceptionConverter();

            var ex = new InvalidOperationException("Something went wrong");
            var json = JsonConvert.SerializeObject(ex, settings);
            Console.WriteLine($"Serialized: {json}");
        }
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="8075237d65ae0f1f3b0a35f9"><a href="~/run-actions/8075237d65ae0f1f3b0a35f9/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/8075237d65ae0f1f3b0a35f9/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

### Adding Failure Converter

`AddFailureConverter` registers a converter for `Cuemon.Diagnostics.Failure`. It serializes the underlying exception using the failure's sensitivity settings:

```csharp
using System;
using Codebelt.Extensions.Newtonsoft.Json.Converters;
using Newtonsoft.Json;

namespace Examples;

public class FailureConverterProgram
{
    public static void Main()
    {
        var settings = new JsonSerializerSettings();
        settings.Converters.AddFailureConverter();
        var failure = new Cuemon.Diagnostics.Failure(new TimeoutException("Request timed out"), Cuemon.Diagnostics.FaultSensitivityDetails.None);
        var json = JsonConvert.SerializeObject(failure, settings);
        Console.WriteLine($"Serialized: {json}");
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="7884ccf1de98c57cc7939644"><a href="~/run-actions/7884ccf1de98c57cc7939644/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/7884ccf1de98c57cc7939644/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

### Adding Data Pair Converter

`AddDataPairConverter` serializes a `DataPair` as an object containing its name, value and type. This example writes a numeric diagnostic value:

```csharp
using System;
using System.Collections.Generic;
using Codebelt.Extensions.Newtonsoft.Json.Converters;
using Newtonsoft.Json;

namespace Examples;

public class DataPairConverterProgram
{
    public static void Main()
    {
        var settings = new JsonSerializerSettings();
        settings.Converters.AddDataPairConverter();

        var diagnosticData = new Cuemon.DataPair<int>("UserId", 12345);

        var json = JsonConvert.SerializeObject(diagnosticData, settings);
        Console.WriteLine($"Serialized: {json}");
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="e0324738e7d1630928170cf4"><a href="~/run-actions/e0324738e7d1630928170cf4/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/e0324738e7d1630928170cf4/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

These extension methods provide fluent, chainable registration of converters and follow the receiver pattern, allowing seamless integration with the Newtonsoft.Json serialization pipeline.

---
uid: Codebelt.Extensions.Newtonsoft.Json.Converters.JsonConverterCollectionExtensions.AddStringEnumConverter
example:
- *content
---

When serializing enumerations to JSON, the default behavior produces numeric values that lack semantic meaning in JSON payloads and require API consumers to consult documentation to understand the status, priority, or permission being represented. Applications typically benefit from serializing enums as strings to improve readability, make API contracts self-documenting, and simplify client-side enum handling without requiring parallel numeric mapping tables.

The `AddStringEnumConverter` method registers a converter that writes enumeration names as strings. Supply a naming strategy to change those names; with no strategy, this example preserves `Active`.

Register the converter in the settings used for serialization:

```csharp
using System;
using Codebelt.Extensions.Newtonsoft.Json.Converters;
using Newtonsoft.Json;

namespace Examples;

enum Status { Active, Inactive, Pending }

class Program
{
    static void Main()
    {
        var settings = new JsonSerializerSettings();

        // Register the converter for enum names
        settings.Converters.AddStringEnumConverter();

        // Serialize an object with enum values
        var data = new { status = Status.Active, message = "Online" };
        var json = JsonConvert.SerializeObject(data, settings);
        
        // Output: { "status": "Active", "message": "Online" }
        Console.WriteLine($"Serialized with enum converter: {json}");
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="07b12c8850005689c155f60b"><a href="~/run-actions/07b12c8850005689c155f60b/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/07b12c8850005689c155f60b/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

---
uid: Codebelt.Extensions.Newtonsoft.Json.Converters.JsonConverterCollectionExtensions.AddStringFlagsEnumConverter
example:
- *content
---

Flagged enumerations represent combinations of values (permissions like Read|Write|Execute) and require special JSON serialization handling to remain readable and parseable by client applications. When serializing flags enums as comma-separated values or numeric combinations, client applications struggle with semantic interpretation, and round-trip accuracy requires clients to maintain their own flag enumeration definitions. In authorization systems and feature toggles, flags represent permission sets or feature combinations that external services need to interpret without internal knowledge of your application's enum definitions.

The `AddStringFlagsEnumConverter` method registers a converter that writes flags as arrays of names. For example, with a camel-case naming strategy, `Permissions.Read | Permissions.Write` becomes `["read", "write"]`.

Pass the strategy to the registration method on the settings used for serialization:

```csharp
using System;
using Codebelt.Extensions.Newtonsoft.Json.Converters;
using Newtonsoft.Json;
using Newtonsoft.Json.Serialization;

namespace Examples;

[Flags]
enum Permissions { Read = 1, Write = 2, Execute = 4 }

class Program
{
    static void Main()
    {
        var settings = new JsonSerializerSettings();
        var namingStrategy = new CamelCaseNamingStrategy();
        // Register the converter - flags enums serialize as arrays of camelCase strings
        settings.Converters.AddStringFlagsEnumConverter(namingStrategy);

        // Serialize an object with flags enum values
        var permissions = Permissions.Read | Permissions.Write;
        var data = new { userPermissions = permissions };
        var json = JsonConvert.SerializeObject(data, settings);
        
        // Output shows flags as array: { "userPermissions": ["read", "write"] }
        Console.WriteLine($"Serialized with flags converter: {json}");
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="59ee868495e57a77500f7b85"><a href="~/run-actions/59ee868495e57a77500f7b85/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/59ee868495e57a77500f7b85/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

---
uid: Codebelt.Extensions.Newtonsoft.Json.Converters.JsonConverterCollectionExtensions.AddExceptionConverter
example:
- *content
---

`AddExceptionConverter` registers an exception converter with options for stack traces and exception data. This example catches an exception, attaches a diagnostic value and serializes it with both options enabled:

```csharp
using System;
using Codebelt.Extensions.Newtonsoft.Json.Converters;
using Newtonsoft.Json;

namespace Examples;

class Program
{
    static void Main()
    {
        var settings = new JsonSerializerSettings();

        // Register converter - exceptions serialize with full diagnostic context
        settings.Converters.AddExceptionConverter(includeStackTrace: true, includeData: true);

        try
        {
            throw new InvalidOperationException("Database connection failed");
        }
        catch (Exception ex)
        {
            ex.Data["Operation"] = "LoadOrder";
            // Serialize the exception to JSON with complete diagnostic context
            var json = JsonConvert.SerializeObject(new { error = ex }, settings);
            Console.WriteLine($"Exception serialized with full context: {json}");
        }
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="7e03b78fae858c91dac48679"><a href="~/run-actions/7e03b78fae858c91dac48679/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/7e03b78fae858c91dac48679/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

---
uid: Codebelt.Extensions.Newtonsoft.Json.Converters.JsonConverterCollectionExtensions.AddTransientFaultExceptionConverter
example:
- *content
---

`AddTransientFaultExceptionConverter` registers a converter for `TransientFaultException`. Its writer delegates to a general exception converter, which must also be registered. Register the specific converter first, then serialize a transient fault:

```csharp
using System;
using Codebelt.Extensions.Newtonsoft.Json.Converters;
using Newtonsoft.Json;

namespace Examples;

class Program
{
    static void Main()
    {
        var settings = new JsonSerializerSettings();

        settings.Converters.AddTransientFaultExceptionConverter();
        settings.Converters.AddExceptionConverter(includeStackTrace: false, includeData: false);

        var signature = new Cuemon.Reflection.MethodSignature("OrderService", "Load", Array.Empty<string>(), Array.Empty<object>());
        var evidence = new Cuemon.Resilience.TransientFaultEvidence(3, TimeSpan.FromMilliseconds(100), TimeSpan.FromMilliseconds(300), TimeSpan.FromMilliseconds(50), signature);
        var fault = new Cuemon.Resilience.TransientFaultException("Could not load the order", new TimeoutException("Connection timed out"), evidence);
        var json = JsonConvert.SerializeObject(fault, settings);
        
        Console.WriteLine($"Resilience diagnostic serialized: {json}");
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="510b9ae4ed989fc4dfd64f57"><a href="~/run-actions/510b9ae4ed989fc4dfd64f57/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/510b9ae4ed989fc4dfd64f57/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

---
uid: Codebelt.Extensions.Newtonsoft.Json.Converters.JsonConverterCollectionExtensions.AddExceptionDescriptorConverterOf
example:
- *content
---

`AddExceptionDescriptorConverterOf<T>` registers a converter for the specified descriptor type. The converter writes the descriptor's code and message; its sensitivity settings control inclusion of the underlying failure and evidence. This example omits both:

```csharp
using System;
using Codebelt.Extensions.Newtonsoft.Json.Converters;
using Cuemon.Diagnostics;
using Newtonsoft.Json;

namespace Examples;

class Program
{
    static void Main()
    {
        var settings = new JsonSerializerSettings();

        settings.Converters.AddExceptionDescriptorConverterOf<ExceptionDescriptor>(
            setup => setup.SensitivityDetails = FaultSensitivityDetails.None
        );

        // Create an exception descriptor with sensitive details
        var exception = new InvalidOperationException("Database service unavailable");
        var descriptor = new ExceptionDescriptor(exception, "DB_SERVICE_ERROR", "The database service is currently unavailable");
        
        var json = JsonConvert.SerializeObject(new { fault = descriptor }, settings);
        Console.WriteLine($"Exception descriptor: {json}");
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="7d39732eb11f0b1b76a149f3"><a href="~/run-actions/7d39732eb11f0b1b76a149f3/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/7d39732eb11f0b1b76a149f3/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

---
uid: Codebelt.Extensions.Newtonsoft.Json.Converters.JsonConverterCollectionExtensions.AddFailureConverter
example:
- *content
---

Register `AddFailureConverter` to serialize a `Cuemon.Diagnostics.Failure` through its underlying exception. The failure's sensitivity settings control whether stack trace and data are included. This example wraps a validation error and serializes it without those details:

```csharp
using System;
using Codebelt.Extensions.Newtonsoft.Json.Converters;
using Cuemon.Diagnostics;
using Newtonsoft.Json;

namespace Examples;

class Program
{
    static void Main()
    {
        var settings = new JsonSerializerSettings();

        settings.Converters.AddFailureConverter();
        var failure = new Failure(new InvalidOperationException("Email is invalid"), FaultSensitivityDetails.None);
        var json = JsonConvert.SerializeObject(failure, settings);
        Console.WriteLine(json);
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="cb5d628ef249611cd49497fd"><a href="~/run-actions/cb5d628ef249611cd49497fd/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/cb5d628ef249611cd49497fd/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

---
uid: Codebelt.Extensions.Newtonsoft.Json.Converters.JsonConverterCollectionExtensions.AddDataPairConverter
example:
- *content
---

`AddDataPairConverter` registers a converter for each `DataPair`. A collection remains a JSON array, with each element containing its `Name`, `Value` when present, and friendly `Type`. This example serializes three diagnostic values:

```csharp
using System;
using System.Collections.Generic;
using Codebelt.Extensions.Newtonsoft.Json.Converters;
using Cuemon;
using Cuemon.Diagnostics;
using Newtonsoft.Json;

namespace Examples;

class Program
{
    static void Main()
    {
        var settings = new JsonSerializerSettings();

        // Register the converter - DataPair collections serialize in compact JSON format
        settings.Converters.AddDataPairConverter();

        // Create diagnostic context using DataPair
        var diagnosticContext = new List<DataPair>
        {
            new DataPair("UserId", 12345, typeof(int)),
            new DataPair("OperationId", "op-789", typeof(string)),
            new DataPair("ServiceVersion", "2.1.0", typeof(string))
        };

        // Serialize each pair as an object in the context array
        var json = JsonConvert.SerializeObject(new { context = diagnosticContext }, settings);
        Console.WriteLine($"Diagnostic context serialized: {json}");
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="9d4a9bf1f8e57595b8d4bf00"><a href="~/run-actions/9d4a9bf1f8e57595b8d4bf00/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/9d4a9bf1f8e57595b8d4bf00/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

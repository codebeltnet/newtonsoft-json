---
uid: Codebelt.Extensions.Newtonsoft.Json.JData
example:
- *content
---

`JData.ReadAll` parses JSON into a hierarchy of `JDataResult` values with paths and CLR types. It materializes the document before returning the results. This example reads the top-level properties of a JSON object:

```csharp
using Codebelt.Extensions.Newtonsoft.Json;
using System;
using System.Linq;

namespace MyApplication
{
    public class JDataStringProgram
    {
        public static void Main()
        {
            var json = @"{
                ""name"": ""Alice"",
                ""age"": 30,
                ""email"": ""alice@example.com""
            }";

            var results = JData.ReadAll(json).ToList();

            foreach (var result in results)
            {
                Console.WriteLine($"Path: {result.Path}");
                Console.WriteLine($"Property: {result.PropertyName}");
                Console.WriteLine($"Value: {result.Value}");
                Console.WriteLine($"Type: {result.Type?.Name}");
                Console.WriteLine("---");
            }
        }
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="08dd1aa6d302d88e707675f3"><a href="~/run-actions/08dd1aa6d302d88e707675f3/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/08dd1aa6d302d88e707675f3/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

### Reading from a Stream

The stream overload accepts reader options, including encoding and whether to leave the stream open. This example reads a formatter's output and flattens the result to find nested user names:

```csharp
using Codebelt.Extensions.Newtonsoft.Json;
using Codebelt.Extensions.Newtonsoft.Json.Formatters;
using System;
using System.IO;
using System.Linq;

namespace MyApplication
{
    public class JDataStreamProgram
    {
        public static void Main()
        {
            var data = new
            {
                users = new[]
                {
                    new { id = 1, name = "Alice" },
                    new { id = 2, name = "Bob" }
                }
            };

            var formatter = new NewtonsoftJsonFormatter();
            var jsonStream = formatter.Serialize(data, data.GetType());

            // Read all values from stream with UTF-8 encoding
            var results = JData.ReadAll(jsonStream, options =>
            {
                options.LeaveOpen = true;
            }).ToList();

            Console.WriteLine($"Top-level results: {results.Count}");

            var userNames = results.Flatten()
                .Where(r => r.PropertyName == "name")
                .Select(r => r.Value)
                .ToList();

            foreach (var name in userNames)
            {
                Console.WriteLine($"User: {name}");
            }
        }
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="6ad2a96e7df09027678c7eca"><a href="~/run-actions/6ad2a96e7df09027678c7eca/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/6ad2a96e7df09027678c7eca/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

### Reading from a JsonReader

Newtonsoft.Json's `JsonReader` API gives fine-grained control over tokenization and supports custom token handling, custom error policies, and integration with Newtonsoft.Json's extension ecosystem. Some applications already use `JsonTextReader` directly or have custom reader implementations that need to be plugged into the streaming extraction pipeline. The `JData.ReadAll(JsonReader)` overload accepts any `JsonReader` instance, enabling composition with existing Newtonsoft.Json code and supporting advanced scenarios like nested readers or custom token processing. This example demonstrates direct usage with a `JsonReader`:

```csharp
using Codebelt.Extensions.Newtonsoft.Json;
using Newtonsoft.Json;
using System;
using System.IO;
using System.Linq;

namespace MyApplication
{
    public class JDataReaderProgram
    {
        public static void Main()
        {
            var json = @"[1, 2, 3, 4, 5]";

            using (var sr = new StringReader(json))
            {
                using (var reader = new JsonTextReader(sr))
                {
                    var results = JData.ReadAll(reader).ToList();

                    Console.WriteLine($"Array contains {results.Count} elements");
                    foreach (var result in results)
                    {
                        Console.WriteLine($"Value: {result.Value}, Type: {result.Type?.Name}");
                    }
                }
            }
        }
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="d4e37f04f3d501e83df225c6"><a href="~/run-actions/d4e37f04f3d501e83df225c6/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/d4e37f04f3d501e83df225c6/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

The returned results expose their hierarchy through `Path`, `Children`, and `Parent`.

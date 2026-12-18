---
uid: Codebelt.Extensions.Newtonsoft.Json.Serialization.ContractResolverExtensions
example:
- *content
---
The following example resolves or provides a default naming strategy from a contract resolver.

```csharp
using System;
using Codebelt.Extensions.Newtonsoft.Json.Serialization;
using Newtonsoft.Json.Serialization;

namespace Examples;

class ContractResolverExtensionsExample
{
    static void Main()
    {
        var resolver = new DefaultContractResolver();
        var namingStrategy = resolver.ResolveNamingStrategyOrDefault();

        Console.WriteLine($"Naming strategy type: {namingStrategy.GetType().Name}");
        var converted = namingStrategy.GetPropertyName("UserName", false);
        Console.WriteLine($"UserName converted to: {converted}");
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="35a706aa082ba5ee43eba48f"><a href="~/run-actions/35a706aa082ba5ee43eba48f/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/35a706aa082ba5ee43eba48f/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

---
uid: Codebelt.Extensions.Newtonsoft.Json.Serialization.ContractResolverExtensions.ResolveNamingStrategyOrDefault
example:
- *content
---

Contract resolvers can use a `NamingStrategy` to transform property names during serialization. Use `ResolveNamingStrategyOrDefault` to apply the resolved strategy elsewhere, such as when formatting an error message. If no strategy is configured, it returns a pass-through strategy for `DefaultContractResolver` and a camel-case strategy for other resolvers. The following example resolves a configured snake-case strategy:

```csharp
// Program.cs
using System;
using Codebelt.Extensions.Newtonsoft.Json.Serialization;
using Newtonsoft.Json.Serialization;

var resolver = new DefaultContractResolver { NamingStrategy = new SnakeCaseNamingStrategy() };
var strategy = resolver.ResolveNamingStrategyOrDefault();
var result = strategy.GetPropertyName("FirstName", false);

Console.WriteLine($"FirstName becomes: {result}");
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="f24f08e49b512f01e417c75f"><a href="~/run-actions/f24f08e49b512f01e417c75f/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/f24f08e49b512f01e417c75f/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

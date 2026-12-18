---
uid: Codebelt.Extensions.AspNetCore.Newtonsoft.Json.ServiceCollectionExtensions
example:
- *content
---

`AddMinimalNewtonsoftJsonOptions` registers the Newtonsoft.Json exception response formatter. Configure fault descriptor options and exception middleware as well; this example sends a failing request and verifies the JSON error response.
```csharp
using System;
using System.Linq;
using System.Net;
using System.Net.Http;
using System.Threading.Tasks;
using Codebelt.Extensions.AspNetCore.Newtonsoft.Json;
using Cuemon.AspNetCore.Diagnostics;
using Cuemon.Extensions.AspNetCore.Diagnostics;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.DependencyInjection;
using Newtonsoft.Json.Linq;

namespace Examples;

public class Program
{
    public static async Task Main()
    {
        var builder = WebApplication.CreateBuilder();
        builder.WebHost.UseUrls("http://127.0.0.1:0");
        builder.Services.AddFaultDescriptorOptions(options => options.FaultDescriptor = PreferredFaultDescriptor.FaultDetails);
        builder.Services.AddMinimalNewtonsoftJsonOptions();
        await using var app = builder.Build();
        app.UseFaultDescriptorExceptionHandler();
        app.MapGet("/fail", () => { throw new InvalidOperationException("Order failed"); });

        await app.StartAsync();
        try
        {
            using var client = new HttpClient { BaseAddress = new Uri(app.Urls.Single()) };
            client.DefaultRequestHeaders.Accept.ParseAdd("application/json");
            using var response = await client.GetAsync("/fail");
            var body = await response.Content.ReadAsStringAsync();
            if (response.StatusCode != HttpStatusCode.InternalServerError || (string)JObject.Parse(body)["error"]?["code"] != "InternalServerError")
            {
                throw new InvalidOperationException($"Unexpected response: {response.StatusCode} {body}");
            }
            Console.WriteLine(body);
        }
        finally
        {
            await app.StopAsync();
        }
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="42665ccf32976dea44d01192"><a href="~/run-actions/42665ccf32976dea44d01192/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/42665ccf32976dea44d01192/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

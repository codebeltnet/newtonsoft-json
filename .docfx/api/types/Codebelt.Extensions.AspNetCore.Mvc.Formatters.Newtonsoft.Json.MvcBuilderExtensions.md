---
uid: Codebelt.Extensions.AspNetCore.Mvc.Formatters.Newtonsoft.Json.MvcBuilderExtensions
example:
- *content
---

Register the Newtonsoft.Json MVC formatters and send a JSON request to a controller. The `JsonProperty` name demonstrates that the input formatter reads the configured JSON.NET contract; the controller echoes the bound model through the output formatter.

The metadata switch enables MVC model metadata in the file-based execution environment used by the run actions.

```csharp
using System;
using System.Linq;
using System.Net.Http;
using System.Text;
using System.Threading.Tasks;
using Codebelt.Extensions.AspNetCore.Mvc.Formatters.Newtonsoft.Json;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Options;
using Newtonsoft.Json;
using Newtonsoft.Json.Linq;

namespace Examples;

public sealed class Order
{
    [JsonProperty("display_name")]
    public string Name { get; set; }
}

[ApiController]
[Route("orders")]
public sealed class OrdersController : ControllerBase
{
    [HttpPost]
    public ActionResult<Order> Post([FromBody] Order order) => order;
}

public class Program
{
    public static async Task Main()
    {
        AppContext.SetSwitch("Microsoft.AspNetCore.Mvc.ApiExplorer.IsEnhancedModelMetadataSupported", true);
        var builder = WebApplication.CreateBuilder();
        builder.WebHost.UseUrls("http://127.0.0.1:0");
        var mvcBuilder = builder.Services.AddControllers();
        mvcBuilder.AddNewtonsoftJsonFormattersOptions(options => options.Settings.Formatting = Formatting.None);
        mvcBuilder.AddNewtonsoftJsonFormatters();
        await using var app = builder.Build();
        app.MapControllers();
        var mvc = app.Services.GetRequiredService<IOptions<MvcOptions>>().Value;
        if (!mvc.InputFormatters.OfType<JsonSerializationInputFormatter>().Any())
        {
            throw new InvalidOperationException("Newtonsoft.Json input formatter is missing.");
        }

        await app.StartAsync();
        try
        {
            using var client = new HttpClient { BaseAddress = new Uri(app.Urls.Single()) };
            using var content = new StringContent("{\"display_name\":\"Alice\"}", Encoding.UTF8, "application/json");
            using var response = await client.PostAsync("/orders", content);
            response.EnsureSuccessStatusCode();
            var body = await response.Content.ReadAsStringAsync();
            if ((string)JObject.Parse(body)["display_name"] != "Alice" || body.Contains('\n'))
            {
                throw new InvalidOperationException("The request was not bound and echoed as expected.");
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
<div class="docfx-run-actions" data-example-id="7ba4d92ab52497e17b16a359"><a href="~/run-actions/7ba4d92ab52497e17b16a359/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/7ba4d92ab52497e17b16a359/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

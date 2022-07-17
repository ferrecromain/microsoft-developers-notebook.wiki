Swagger is a collection of tools for designing, generating and **documenting** REST APIs. It is based on the *OpenAPI* specification and is implemented in ASP.NET Core through *SwashBuckle*.

# Installing and configuring SwashBuckle

Let's install the nuget package [Swashbuckle.AspNetCore](https://www.nuget.org/packages/Swashbuckle.AspNetCore/) in the Web API application project we want to document.

In the file ```startup.cs```, let's add in the service collection (method ```ConfigureService```) the Swagger generator:

```csharp
services.AddSwaggerGen(c =>
{
    c.SwaggerDoc("v1.0", new OpenApiInfo { Title = "Mon application WebAPI", Version = "v1.0" });

    // Indiquer à Swagger l'emplacement de la documentation XML.
    var xmlFile = $"{Assembly.GetExecutingAssembly().GetName().Name}.xml";
    var xmlPath = Path.Combine(AppContext.BaseDirectory, xmlFile);
    c.IncludeXmlComments(xmlPath);
});
```

Then let's activate the middleware (method ```Configure```) to:
1. Serve the Swagger endpoint containing the OpenAPI specification in JSON format.
2. Serve the Swagger UI web application.

```csharp
app.UseSwagger();
app.UseSwaggerUI(c =>
{
    c.SwaggerEndpoint("/swagger/v1/swagger.json", "Mon application WebAPI v1.0");
});
```

Finally in the project configuration file, we want to be able to generate the ```/bin/<ProjectName>.xml``` file containing all the XML documentation and not be notified of undocumented public members.

```xml
<PropertyGroup>
    <TargetFramework>netcoreapp3.1</TargetFramework>
    <GenerateDocumentationFile>true</GenerateDocumentationFile>
    <NoWarn>CS1591</NoWarn>
</PropertyGroup>
```

Now if we start our project, and access the address ```/swagger/v1/swagger.json``` previously defined, we will get the current OpenAPI specification of our application.

# Documenting its endpoints

In the following controller, a set of XML attributes and comments have been used to document it and its endpoint :

```csharp
/// <summary>
/// Operations about felines
/// </summary>
[ApiController]
[Route("[controller]")]
[Produces(MediaTypeNames.Application.Json)]
public class FelinesController : ControllerBase
{
    /// <summary>
    /// Get felines that match the pattern
    /// </summary>
    /// <param name="pattern">Search pattern </param>
    /// <response code="200">Returns the matching felines</response>
    /// <response code="400">Request cannot be completed, check output for more details</response>
    [ProducesResponseType(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    [HttpGet("contains/{pattern}")]
    public IEnumerable<string> Search([Required, StringLength(5)] string pattern)
    {
        var words = new List<string>() {"Tigre", "Guépard", "Jaguar"};
        return words.Where(p => p.Contains(pattern));
    }
}
```

From the above code, **SwaggerUI** will be able to provide us with the following documentation at ```/swagger/index.html``` :

![Documentation de l'API via Swagger UI](/media/development/swagger/swagger-ui.png)
# SystemLibrary Common Framework

## Description
**Framework for every .NET application.**

Caching, resilient HTTP calls, logging, config and server-side JavaScript rendering for .NET 10+, in one package.

## Requirements
&gt;= .NET 10

## Access & Contribute  
[**GitHub Source (private repository)**](https://github.com/systemlibrary/systemlibrary-common-framework-private)

To request access, email `support@systemlibrary.com` with your GitHub username.

Read-only access is granted on request — no questions asked.  

## Start here
[Installation](https://systemlibrary.github.io/systemlibrary-common-framework/install/) · [Tutorial](https://systemlibrary.github.io/systemlibrary-common-framework/tutorial/) · [Documentation](https://systemlibrary.github.io/systemlibrary-common-framework/documentation/)

## ⚡ Server-side render JavaScript from C#
Render your JavaScript components on the server with V8, using C# models as props. Common sensitive properties, such as `Password`, are left out.

```csharp
// In Program.cs:
Application.Start(options: new FrameworkOptions { ServerScriptPaths = ["/dist/ssr.min.js"] });

// In a ViewComponent:
return new JavaScriptComponentResult(model, null, new JavascriptResultOptions { ComponentName = "Accordion" });
```
[How SSR works](https://systemlibrary.github.io/systemlibrary-common-framework/documentation/ssr.html)

## 🧠 Cache in one line
No cache keys to invent: they're generated from the method, scoped variables and user roles. Pass your own key for per-user data.


```csharp
var user = Cache.Get(() => repository.GetUser(id));
```
[Cache docs](https://systemlibrary.github.io/systemlibrary-common-framework/documentation/cache.html)

## 🌐 HTTP calls that handle hiccups
Reuses `HttpClient` instances and retries GET and POST on 502 and 504 by default.

```csharp
var response = "https://api.example.com/data".GetRequest<string>();
```
[Client docs](https://systemlibrary.github.io/systemlibrary-common-framework/documentation/client.html)

## 📦 Also included
- Global `Log` with `Log.Dump()`
- JSON config files mapped to C# classes, per environment
- API controllers with automatic `/docs`
- Metrics UI at `/metrics/ui`
- `.Encrypt()` and `.Decrypt()`, using AES-GCM by default
- Compression and enum extensions

## 💳 License
**The framework is free to use.**

Need more? [Go Pro](https://systemlibrary.github.io/systemlibrary-common-framework/pro/) for extras such as metrics, cache fallback and the circuit breaker.

## 🤝 Source and contributing
For read access to the private source repository, email `support@systemlibrary.com` with your GitHub username.
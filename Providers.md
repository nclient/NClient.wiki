Providers give additional implementations for sending HTTP requests, serialization, and resilience. You can use the providers listed below or implement your own.  

<a name="providers-rest" />  

## NClient.Providers.Api.Rest
The package [NClient.Providers.Api.Rest](https://www.nuget.org/packages/NClient.Providers.Api.Rest) implements the conversion of an interface method call into a REST request. This package is included in the [NClient](https://www.nuget.org/packages/NClient) package dependencies and is the default provider for REST clients. To use this provider, you need to call the `UsingRestApi` method when building a client.

<a name="providers-http-system" />  

## NClient.Providers.Transport.Http.System
The package [NClient.Providers.Transport.Http.System](https://www.nuget.org/packages/NClient.Providers.Transport.Http.System) implements transport to the endpoint for requests over HTTP using `System.Net.Http`. This package is included in the [NClient](https://www.nuget.org/packages/NClient) package dependencies and is the default provider for the HTTP transport implementation. To use this provider, you need to call the `UsingSystemHttpTransport` method (or its alias `UsingHttpTransport`) when building a client.

<a name="providers-restsharp" />  

## NClient.Providers.Transport.Http.RestSharp
The package [NClient.Providers.Transport.Http.RestSharp](https://www.nuget.org/packages/NClient.Providers.Transport.Http.RestSharp) implements transport to the endpoint for requests over HTTP using the RestSharp library. This can be useful, for example, to switch from the RestSharp library to NClient - you can return standard RestSharp (IRestResponse) responses from client interface methods. 
To use `RestSharp` client instead of the default one, you need to install package and use the `UsingRestSharpTransport` method:
```C#
IMyClient myClient = NClientGallery.Clients.GetRest()
    .For<IMyClient>(host: "http://localhost:8080")
    .UsingRestSharpTransport()
    .Build();
```
Keep in mind that RestSharp uses legacy `HttpWebRequest`, so it won't work in Blazor.

<a name="providers-json-system" />  

## NClient.Providers.Serialization.Json.System
The package [NClient.Providers.Serialization.Json.System](https://www.nuget.org/packages/NClient.Providers.Serialization.Json.System) implements JSON serialization using `System.Text.Json`. This package is included in the [NClient](https://www.nuget.org/packages/NClient) package dependencies and is the default provider for the serialization implementation. To use this provider, you need to call the `UsingSystemJsonSerialization` method (or its alias `UsingJsonSerializer`) when building a client.

<a name="providers-newtonsoft" />  

## NClient.Providers.Serialization.Json.Newtonsoft
The package [NClient.Providers.Serialization.Json.System](https://www.nuget.org/packages/NClient.Providers.Serialization.Json.System) implements JSON serialization using `Newtonsoft.Json`. This package will be useful if you need deserialization of generics or some Newtonsoft functionality. If you want to use `Newtonsoft.Json` for serialization, you need to install package and use the `UsingNewtonsoftJsonSerialization` method:
```C#
IMyClient myClient = NClientGallery.Clients.GetRest()
    .For<IMyClient>(host)
    .UsingNewtonsoftJsonSerialization()
    .Build();
```

<a name="providers-xml-system" />  

## NClient.Providers.Serialization.Xml.System
The package [NClient.Providers.Serialization.Json.System](https://www.nuget.org/packages/NClient.Providers.Serialization.Json.System) implements XML serialization using `System.Xml.Serialization`. If you want to use `System.Xml.Serialization` for serialization, you need to install package and use the `WithSystemXmlSerialization` method:
```C#
IMyClient myClient = NClientGallery.Clients.GetRest()
    .For<IMyClient>(host)
    .WithSystemXmlSerialization()
    .Build();
```

<a name="providers-polly" />  

## NClient.Providers.Resilience.Polly
The package [NClient.Providers.Resilience.Polly](https://www.nuget.org/packages/NClient.Providers.Resilience.Polly) implements resilience for client method calls. This package is included in the [NClient](https://www.nuget.org/packages/NClient) package dependencies and is the default provider for resilience. To use this provider, you need to call the `WithPolly*` method and other with the prefix `Polly`.

<a name="providers-http-response" />  

## NClient.Providers.Mapping.HttpResponses
The package [NClient.Providers.Mapping.HttpResponses](https://www.nuget.org/packages/NClient.Providers.Mapping.HttpResponses) implements mapping to a set of models representing HTTP responses with deserialized data that can be used as return types of client methods. This package is included in the [NClient](https://www.nuget.org/packages/NClient) and the mapper from the package is already in the client. To use this provider for custom clients, you need to call the `WithResponseToHttpResponseMapping` method when building a client.

<a name="providers-language-ext" />  

## NClient.Providers.Mapping.LanguageExt
The package [NClient.Providers.Mapping.LanguageExt](https://www.nuget.org/packages/NClient.Providers.Mapping.LanguageExt) implements mapping to a set of monads from LanguageExt library that can be used as return types of client methods. To use this provider, you need to call the `WithResponseToMonadMapping` method when building a client.
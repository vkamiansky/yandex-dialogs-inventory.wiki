First of all, you should run docker container of _Jaeger_: 

* `docker run -d --name jaeger -e COLLECTOR_ZIPKIN_HTTP_PORT=9411 -p 5775:5775/udp -p 6831:6831/udp -p 6832:6832/udp  -p 5778:5778 -p 16686:16686 -p 14268:14268 -p 9411:9411 jaegertracing/all-in-one:latest `

After the previous step the _Jaeger_ UI interface is available on `http://localhost:16686`

* Then add package of _Jaeger_ and _OpenTracing_ to the project via the following commands:
`dotnet add package Jaeger` and
`dotnet add package OpenTracing.Contrib.NetCore`

Afterwards, the simple service of Jaeger is available upon the following DI code:

    services.AddSingleton<ITracer>(serviceProvider =>  
    {  
        string serviceName = Assembly.GetEntryAssembly().GetName().Name;  
      
        ILoggerFactory loggerFactory = serviceProvider.GetRequiredService<ILoggerFactory>();  
      
        ISampler sampler = new ConstSampler(sample: true);  
      
        ITracer tracer = new Tracer.Builder(serviceName)  
            .WithLoggerFactory(loggerFactory)  
            .WithSampler(sampler)  
            .Build();  
      
        GlobalTracer.Register(tracer);  
      
        return tracer;  
    });  
    services.AddOpenTracing(); 
***
P.S. Currently, this functionality is replaced to the extension methods.
Finally, you can use the Jaeger UI to trace the GET/POST methods processed by the AliceInventory in the UI

# Service Interceptor
The Services enable an application to intercept request messages so that you can add custom logic to an operation. You can use this custom logic to validate data in incoming messages.


## WCF Webservice Interceptor
### There are 4 interceptors in WCF Service.
 1. **Parameter Inspector** – To inspect or modify parameter values.
 2. **Message Inspector** – To inspect or modify the message itself.
 3. **Message Formatter** – To format the message based on the needs.
 4. **Operation Selector** – To select a particular operation to be invoked.

### We have used Message Inspector-
 1. The **MessageInterceptor** separate class library consisting below class –
 2. The **CustomServiceBehaviorAttribute** is created by inherit IServiceBehavior and used to configure the WCF service class behavior.
    Below are implemented methods- 
    1. **AddBindingParameters** method.
    2. **Validate** method.
    3. **ApplyDispatchBehavior** method – This is used to configure the message interceptor like below – 
    4. The **serviceHostBase.ChannelDispatchers** is a list of channel dispatchers. So we can get each channel dispatcher from it.
    5. The channel **dispatcher.Endpoints** are the list of WCF endpoints configured for that service. So we can get each endpoint dispatcher from it.
    6. The **endpointDispatcher.DispatchRuntime.MessageInspectors.Add(inspector)** is used to add the message inspector instance to the WCF service configured endpoint dispatcher.
  3. The **MessageInspector** is created by inheriting **IDispatchMessageInspector** and used to configure the Message inspector. 
     Below are implemented methods-
        1. The **AfterReceiveRequest** method is used to manipulate the incoming request.
        2. The **BeforeSendReply** method is used to manipulate the requested service response.

### Web API 2 Interceptor
 1. Add the **ServiceInterceptorAttribute** class in the folder of the **MessageInterceptor** separate class library.
 2. Inherited by **ActionFilterAttribute** and **IActionFilter** and override the below method- 
    1. The **OnActionExecuting** method is executing before the action of the web API service executes.
       Inside this method calling base class method like `base.OnActionExecuting(actionContext);`.
    2. The **OnActionExecuted** method is executing after the action of the web API service execute. 
       Inside this method calling base class method like `base.OnActionExecuted(actionExecutedContext);`.
 3. The **ServiceInterceptorAttribute** is used as an attribute of action and controller level and globally by configuring in WebApiConfig.cs class.
    Example -  `config.Filters.Add(new ServiceInterceptorAttribute());`
             

### Creating of NuGet package of the MessageInterceptor separate class library–
 1. We have created NuGet of it. Below the step to create NuGet –
 2. Download the nuget.exe file and put it inside the root folder of the class library project.
 3. Open CMD of that path and execute the below command – `NuGet spec`
 4. Then you find the file name as project name with extension .nuspect like –
      `MessageInterceptor.nuspec`
 5. Open .nuspect file in edit mode and modified all required filed and add dependency inside metadata section-
>  
>          <dependencies>
>  	         <dependency id="Newtonsoft.Json" version="12.0.1"/>
>          </dependencies>

 6. Save .nuspect file and run again another command on that path – `Command - NuGet pack`
 8. Now, the Nuget package is created at the project root path. With the name of the Id property of the metadata section in the .suspect file. Like below – 
     `MessageInterceptor.1.0.0.nupkg`


### Uses Of NuGet Packages in WCF service
 1. Add the Nuget package inside the WCF service project.
 2. And decorate CustomServiceBehavior attribute at service class level. Like below -
>         
>           [CustomServiceBehavior]
>           public class SampleService: ISampleService
 3. Now your WCF service has been ready to track the incoming request and response by the below method that you have implemented in the Message 
    inspector class.
    1. The AfterReceiveRequest method is used to manipulate the incoming request.
    2. The BeforeSendReply method is used to manipulate the requested service response.


**OR**

By the configuration of the web.config file

1. The add the **CustomInspectorBehavior** inside **<extensions>** section like below-
>  
>       <extensions>
>         <behaviorExtensions>
>           <add name="customInspectorBehavior" type="MessageInterceptor.CustomInspectorBehaviorExtension, MessageInterceptor" />
>         </behaviorExtensions>
>       </extensions>
2. Then enable the **<customInspectorBehavior>** to support  **serviceBehaviors**  inside **<behaviors>** section like below-

>        <serviceBehaviors>
>         <behavior name="withCustomInspectorBehavior">
>           <serviceMetadata httpGetEnabled="true" />
>           <serviceDebug includeExceptionDetailInFaults="true" />
>           <customInspectorBehavior />
>         </behavior>
>        </serviceBehaviors>
3. Then configure the **<service>** behavior inside **<services>** section for both protocal(SOPA and HTTP) like below-
>    
>      <services>
>       <service name="WcfServiceDemo.TestService" behaviorConfiguration="withCustomInspectorBehavior">
>         <endpoint name="RESTEndpoint" address="api" binding="webHttpBinding" contract="WcfServiceDemo.ServiceContracts.ITestService" behaviorConfiguration="webBehavior">
>         </endpoint>
>         <endpoint name="SOAPEndpoint" address="soap" binding="basicHttpBinding" contract="WcfServiceDemo.ServiceContracts.ITestService">
>         </endpoint>
>       </service>
>       <service name="WcfServiceDemo.SampleService" behaviorConfiguration="withCustomInspectorBehavior">
>         <endpoint name="RESTEndpoint" address="api" binding="webHttpBinding" contract="WcfServiceDemo.ServiceContracts.ISampleService" behaviorConfiguration="webBehavior">
>         </endpoint>
>         <endpoint name="SOAPEndpoint" address="soap" binding="basicHttpBinding" contract="WcfServiceDemo.ServiceContracts.ISampleService">
>         </endpoint>
>       </service>
>     </services>

### For excluding the methods to execute interceptor from  WCF servies

   1. Create the CheckInterceptor class and inherit by ICheckWcfInterceptor that has been implemented in the NuGet package-
>     Interface -- 
>     public interface ICheckWcfInterceptor
>     {
>         bool DoIntercept(List<HeaderModel> headers, MessageBuffer messageBuffer);
>         
>     }
>     // Implementation of above interface in WCF service-
>     public class CheckInterceptor : ICheckWcfInterceptor
>     {
>         public bool DoIntercept(List<HeaderModel> headers, MessageBuffer messageBuffer)
>         {
>             //Payload of WCF service
>             var message = messageBuffer.CreateMessage();
>             if (message.IsEmpty)
>             {
>                 //do logic here
>             }
>             return true;
>         }
>     }
   2. Then, Add the AppSetting CheckInterceptType(its fiixed) key and value is class info (class name with namespace) with assembly name with comma separat-
>         <add key="CheckInterceptType" value="WcfServiceDemo.CheckInterceptor, WcfServiceDemo.dll" />
>         // WcfServiceDemo is namespace of CheckInterceptor
>         // WcfServiceDemo.dll is assembly name

### Uses Of NuGet Packages in Web API 2
1. Add the Nuget package inside the Web API 2 project.
2. The InterceptorFilter Attribute is uses below- 
    1. Global level use - 
       `config.Filters.Add(new InterceptorFilterAttribute());`
    1. Controller level use -  
      ` [InterceptorFilter]`
      `public class EmployeeController: ApiController`
    2. Action level use -  
       `[InterceptorFilter]`
       `public IHttpActionResult GetEmployees()`

### For excluding the methods to execute interceptor from Web API 2 services

   1. Create the CheckInterceptor class and inherit by ICheckWcfInterceptor that has been implemented in the NuGet package-
>     Interface -- 
>     public interface ICheckApiInterceptor
>     {
>         bool DoIntercept(List<HeaderModel> headers, string payload);
>     }
>     // Implementation of above interface in WCF service-
>     public class CheckInterceptor : ICheckApiInterceptor
>     {
>         public bool DoIntercept(List<HeaderModel> headers, string payload)
>         {
>             //in case of get action, payoad will empty 
>             if (string.IsNullOrEmpty(payload))
>             {
>                 //do logic here
>             }
>             return true;
>         }
>     }
   2. Then, Add the AppSetting CheckInterceptType(its fiixed) key and value is class info (class name with namespace) with assembly name with comma separate in Web.config file-
>         <add key="CheckInterceptType" value="WebAPIDemo.Services.CheckInterceptor, WebAPIDemo.dll" />
>         // WebAPIDemo.Services is namespace of CheckInterceptor 
>         // WebAPIDemo.dll is assembly name

## DotNet Core Service Interceptor
### MessageInterceptor.Core class library
1. Created the **MessageInterceptor.Core** separate class library of DotNet.Core
2. Add the **ServiceInterceptorAttribute** class by inheriting **Attribute, IActionFilter** and override the below method-
   1. The **OnActionExecuting** method is executing before the action of the web API service executes.
   2. The **OnActionExecuted** method is executing after the action of the web API service execute. 
3. The **ServiceInterceptorAttribute** is used as an attribute of action and controller level and globally by configuring in Startup.cs class.
>
>            services.AddControllers(option =>
>             {
>                 option.Filters.Add<ServiceInterceptorAttribute>();
>             });

### For NuGet package 
1. By Check the `Generate NuGet package on build` checkbox inside the packages section of project properties. It will automatically create NuGet packages inside the bin folder of the project.


### For excluding the methods to execute interceptor for DotNet.Core service
1. Create the **CheckInterceptor **class and inherit by **ICheckInterceptor** that has been implemented in the NuGet package-
>     Interface -- 
>     public interface ICheckInterceptor
>     {
>         public bool DoIntercept(List<HeaderModel> headers, string payload);
>     }
>     // Implementation of above interface in DotNet.Core service-
>     public bool DoIntercept(List<HeaderModel> headers, string payload)
>     {
>       if (string.IsNullOrEmpty(payload))
>       {
>                 //logic here
>        }
>             return true;
>     }
2. Add the AssemblyInfo section in the appsetting.json file in dotnet.core application.
>  
>  "AssemblyInfo": {
>     "AssemblyName": "WebAPIDemo.Core.dll",
>     "ClassInfo": "WebAPIDemo.Core.Services.CheckInterceptor"
>   }
>   // WebAPIDemo.Core.Services is namespace of CheckInterceptor 
>   // WebAPIDemo.Core.dll is assembly name
3. Add below line in startup.cs file inside ConfigureServices method - 
>   services.Configure<AssemblyInfo>(options => Configuration.GetSection("AssemblyInfo").Bind(options));






# Thank You!





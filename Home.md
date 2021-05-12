# WCF Webservice Interceptor
### There are 4 interceptors in WCF Service.
 1. Parameter Inspector – To inspect or modify parameter values.
 2. Message Inspector – To inspect or modify the message itself.
 3. Message Formatter – To format the message based on the needs.
 4. Operation Selector – To select a particular operation to be invoked.

## We have used Message Inspector-
 1. The WcfMessageInterceptor separate class library consisting below class –
 2. The CustomServiceBehaviorAttribute is created by inherit IServiceBehavior and used to configure the WCF service class behaviour.
    Below are implemented methods- 
    1. AddBindingParameters method.
    2. Validate method.
    3. ApplyDispatchBehavior method – This is used to configure the message interceptor like below – 
    4. The serviceHostBase.ChannelDispatchers is a list of channel dispatchers. So we can get each channel dispatcher from it.
    5. The channel dispatcher. Endpoints are the list of WCF endpoint configured for that service. So we can get each endpoint dispatcher from it.
    6. The endpointDispatcher.DispatchRuntime.MessageInspectors
.Add(inspector) is used to add the message inspector instance to the WCF service configured endpoint dispatcher.
  3. The MessageInspector is created by inherit IDispatchMessageInspector and used to configure the Message inspector. 
     Below are implemented methods-
        1. The AfterReceiveRequest method is used to manipulate the incoming request.
        2. The BeforeSendReply method is used to manipulate the requested service response.

# Creating of NuGet package of the WcfMessageInterceptor separate class library–
 1. We have created NuGet of it. Below the step to create NuGet –
 2. Download the nuget.exe file and put it inside the root folder of the class library project.
 3. Open CMD of that path and execute the below command – `NuGet spec`
 4. Then you find the file name as project name with extension .nuspect like –
      WcfMessageInterceptorDemo.nuspec
 5. Open. nuspect file in edit mode and modified all required filed and add dependency inside metadata section like 
`<dependencies>`
		`<dependency id="Newtonsoft.Json" version="13.0.1"/>`
	`</dependencies>`

 6. Save .nuspect file and run again another command on that path – ` Command - nuget pack`
 8. Now Nuget package created at project root path with the name of Id property of metadata section in .suspect file. Like below – 
     `WcfMessageInterceptor.1.0.0.nupkg  `


# Uses Of NuGet Packages
 1. Add the Nuget package inside the WCF service project.
 2. And decorate CustomServiceBehavior attribute at service class level. Like below 
`[CustomServiceBehavior]`
`public class SampleService: ISampleService`
 3. Now your WCF service has been ready to track the incoming request and response by the below method that you have implemented in the Message inspector class.
    1. The AfterReceiveRequest method is used to manipulate the incoming request.
    2. The BeforeSendReply method is used to manipulate the requested service response.









# Thank You!





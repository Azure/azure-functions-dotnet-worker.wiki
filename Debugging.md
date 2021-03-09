>_Release candidate instructions. Requires RC packages_

> NOTE: To debug your Worker, you must be using the Azure Functions Core Tools version 3.xxx or higher

In your worker directory (or your worker's build output directory), run:
```
func host start --dotnet-isolated-debug
```

Core Tools will run targeting your worker and the process will stop with the following message:

```
Azure Functions .NET Worker (PID: <process id>) initialized in debug mode. Waiting for debugger to attach...
```

Where `<process id>` is the ID for your worker process. 

At this point, your worker process wil be paused, waiting for the debugger to be attached. You can now use Visual Studio to manually attach to the process (to learn more, see [how to attach to a running process](https://docs.microsoft.com/en-us/visualstudio/debugger/attach-to-running-processes-with-the-visual-studio-debugger?view=vs-2019#BKMK_Attach_to_a_running_process))

Once the debugger is attached, the process execution will resume and you will be able to debug.
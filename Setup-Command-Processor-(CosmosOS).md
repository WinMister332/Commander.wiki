### I will continue this page later, sorry for the inconvenience.

Once you've installed the WMCommandFramework DLL or the Nuget package and installed [COSMOS](https://www.github.com/CosmosOS/Cosmos)you need to setup your COSMOS kernel to be able to use the `CommandProcessor`.

To do this you must first add a 'using' directive for this framework in your main kernel class.
Add the following line to your main kernel class: `using CMD = WMCommandFramework;`.

```CSharp
using System;
using System.Text;
using System.Collections.Generic;
using Sys = Cosmos.System;
//Add the using directive here.
using CMD = WMCommandFramework;
```

Now, after we've added a 'using' directive to the main kernel class, we need to setup the framework itself to be used with the current project.
In the main kernel class (Kernel.cs) inside the `BeforeRun()` method, we need to initialize the `CommandProcessor` and any required values.

Inorder to initialize the `CommandProcessor` we need to set a field with the name 'processor' just above the `BeforeRun()` method. `private CMD.CommandProcessor processor = null;

Now, we can initialize the `CommandProcessor` in `BeforeRun()`.

```CSharp
private CMD.CommandProcessor processor = null;
protected override void BeforeRun()
{
    //If you want to use a custom 'CommandInvoker', set the value in 'CommandProcessor'.
    processor = new CommandProcessor();
}
```

Now we're able to set the required properties and values for `CommandProcessor`, the values we care about the most is; `processor.DebugMode` (If you care for debug output), `processor.DefaultForgroundColor`, `processor.DefaultBackgroundColor`, `processor.`

```CSharp
private CMD.CommandProcessor processor = null;
public Program()
{
    //If you want to add your own 'CommandInvoker' point the invoker as a parameter in `CommandProcessor()`
    processor = new CMD.CommandProcessor();
}
```

Read Next:
* [Create Commands](https://github.com/WinMister332/WMCommandFramework/wiki/Create-Commands)
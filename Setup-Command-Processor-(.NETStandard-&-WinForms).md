Once you've installed the WMCommandFramework DLL or the Nuget package you need to setup your .NETStandard or WinForms project to use the framework.

To do this you must first add a 'using' directive for this framework in your main class.
Add the following line to your main class: `using CMD = WMCommandFramework;`.

```CSharp
using System;
using System.Text;
using System.Linq;
using System.Collections;
using System.Collections.Generic;
//Add the using directive here.
using CMD = WMCommandFramework;
```

Now, after we've added a 'using' directive to the main class, we need to setup the framework itself to be used with the current project.
In the main project class, point the "Main" method to `new Program().Run(args);`

```CSharp
public class Program 
{
    static void Main(string[] args) => new Program().Run(args);
}
```

You will be given an error, that's because the "Run()" method does not exist, you need to create the constructor for the 'Program' class and the "Run()" method.

```CSharp
public class Program
{
    static void Main(string[] args) => new Program().Run(args);

    public Program()
    {
        
    }

    public void Run(string[] args)
    {

    }
}
```

Now we're ready to setup WMCommandFramework for use with our project. We first need to setup the `CommandProcessor` to do this, create a field above the 'Program' constructor `private CMD.CommandProcessor processor = null;` and initialize the processor in the constructor.

```CSharp
private CMD.CommandProcessor processor = null;
public Program()
{
    //If you want to add your own 'CommandInvoker' point the invoker as a parameter in `CommandProcessor()`
    processor = new CMD.CommandProcessor();
}
```

The processor itself has been initialized, but we still need to set defaults and values to the processor.
The main values we need to set are: `processor.DebugMode` (if you want debug output), `processor.Message`, `processor.DefaultForegroundColor`, `processor.DefaultBackgroundColor`, and `processor.ApplicationName`.
Add these values below the processor initalizer in our constructor.

```CSharp
private CMD.CommandProcessor processor = null;
public Program()
{
    //If you want to add your own 'CommandInvoker' point the invoker as a parameter in `CommandProcessor()`
    processor = new CMD.CommandProcessor();
    processor.DebugMode = false; //False by default.
    processor.DefaultForegroundColor = ConsoleColor.White; //ConsoleColor.White by default.
    processor.DefaultBackgroundColor = ConsoleColor.Black; //ConsoleColor.Black by default.
    //CMD.AppName has 1 additional overload for 'CommandCopyright' if you want a copyright add that as a parameter.
    processor.ApplicationName = new CMD.AppName("Name of your application", new CMD.CommandVersion(0, 0, 1));
    //CMD.Message is the message or text that is displayed in the 'input' field of the console.
    //You can set 'processor.DisplayEcho' to false to disable the message.
    processor.Message = processor.Message = new CMD.InputMessage(new CMD.InputMessage.Message("[Type 'help' for help]:", ConsoleColor.DarkCyan), CMD.InputMessage.Message.ResetColor);
    //Add commands here. (Read "Create Commands")
}
```

Finally, we want to run the command processor. The processor detects text inputted to the console and forwards it to the "CommandInvoker" to be parsed and invoked along with any arguments.
Add this final line to your "Run()" method to process commands.
`processor.Process();` takes 1 additional overload. The boolean (true/false) will determine if the processor will infinitely loop and continue detecting commands until `processor.ExitProcessor` is true. If you're using your own loop, do NOT add this.

Now that you've setup the command processor to use and invoke commands your "Main" class should look like this.

```CSharp
using System;
using System.Text;
using System.Linq;
using System.Collections;
using System.Collections.Generic;
//Add the using directive here.
using CMD = WMCommandFramework;

public class Program
{
    static void Main(string[] args) => new Program().Run(args);

    public Program()
    {
        processor = new CMD.CommandProcessor();
        processor.DebugMode = false;
        processor.DefaultForegroundColor = ConsoleColor.White;
        processor.DefaultBackgroundColor = ConsoleColor.Black;
        processor.ApplicationName = new CMD.AppName("Name of your application", new CMD.CommandVersion(0, 0, 1));
        processor.Message = processor.Message = new CMD.InputMessage(new CMD.InputMessage.Message("[Type 'help' for help]:", ConsoleColor.DarkCyan), CMD.InputMessage.Message.ResetColor);
    }

    public void Run(string[] args)
    {
        processor.Process();
    }
}
```

You can now type commands into the terminal and they're processed for you. If you want to create commands read the "Create Commands" page of this wiki.

Read Next:
* [Create Commands](https://github.com/WinMister332/WMCommandFramework/wiki/Create-Commands)
This guide will show you how you can use Commander with your Cosmos OS Project.

In your Kernel.cs class you need to import the Commander namespace.

Go to the top of your kernel class, normally it should look something like this:
```CSharp
using System;
using System.Collections.Generic;
using System.Text;
using Sys = Cosmos.System;
```
We need to add the Commander namespace to the using block above within your kernel.cs class. The code you need for the imports is: `using CMD = Commander;` that'll import the code so it can be used in your kernel class.

Now that we've added the namespace, the next step would be to add a field for our command processor.
Just above your 'BeforeRun()' method, add the following field: `private CMD.Processor processor = null;`.

Now we need to initialize and setup the processor. Go to your 'BeforeRun()' and add the code needed to initialize and setup  the command processor.

```CSharp
processor = new CMD.CommandProcessor();
//The following values and properties below may be changed to suit your needs.
//The application name.
//The name of your application, the version, the copyright.
processor.ApplicationName = new CMD.AppName("Commander", new CMD.CommandVersion(1, 0, 1, "BETA2"), new CMD.CommandCopyright("Nerdhub"));
//These denote the default color scheme Commander will use. They do NOT (automatically) set the console color.
processor.DefaultBGColor = ConsoleColor.Black; //Refers to the Background color.
processor.DefaultFGColor = ConsoleColor.White; //Refers to the foreground color.
//The message, prompt, or text to display while waiting for input.
processor.Message = new CMD.TerminalMessage(
    new CMD.TerminalMessage.Message(ConsoleColor.Green, $"Administrator"),
    new CMD.TerminalMessage.Message(ConsoleColor.DarkCyan, $"@{processor.AppName.GetName()}"),
    CMD.TerminalMessage.Message.RESET_COLOR
    );
```

That's pretty much all that is needing for setup, the last thing to do is to call the 'Proccess()' function which will start processing command input.

Go to your 'Run()' function, and enter the code: `processor.Process(false);`, the boolean value 'false' tells the processor whether or not it should loop the process function automatically, we don't need that since the 'Run()' method already loops through all code in it's function, so having the processor do that too would be redundant.


---

Read Next:
* [Creating Commands](https://github.com/WinMister332/Commander/wiki/Create-Commands)
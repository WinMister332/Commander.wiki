Now comes the fun part, creating custom commands.
To create commands we need a class that extends upon the `CMD.Command` class.
Setup your new command class similar to the code below.
```CSharp
public class Echo : CMD.Command
{

}
```

There's already a command with the name "Echo" packaged with WMCommand framework. But, we'll be creating another one anyway to show how to override our custom command(s) with existing ones.
Before we do this our command is not complete, as you can tell there's errors being thrown by our new "Echo" class.
Import the class to get the overrides in our class, it should now look like this.
```CSharp
public class Echo : CMD.Command
{
    public override string[] Aliases()
    {
        throw new NotImplementedException();
    }

    public override CMD.CommandCopyright Copyright()
    {
        throw new NotImplementedException();
    }

    public override string Description()
    {
        throw new NotImplementedException();
    }

    public override string Name()
    {
        throw new NotImplementedException();
    }

    public override void OnInvoke(CMD.CommandInvoker invoker, CMD.CommandArguments args)
    {
        throw new NotImplementedException();
    }

    public override string Syntax()
    {
        throw new NotImplementedException();
    }

    public override CMD.CommandVersion Version()
    {
        throw new NotImplementedException();
    }
}
```

Fill in everything you need for your command, I'll fill in everything we need in for our new "Echo" class.
After filling everything in, our new echo class looks like such.

```CSharp
public class Echo : CMD.Command
{
    public override string[] Aliases() => new string[] { "print", "return" };

    public override CMD.CommandCopyright Copyright() => CMD.CommandCopyright.EMPTY;

    public override string Description() => "Sends a message to the console.";

    public override string Name() => "echo";

    public override void OnInvoke(CMD.CommandInvoker invoker, CMD.CommandArguments args)
    {
        if (!args.IsEmpty())
        {
            if (args.ContainsArgument("@on"))
                invoker.GetProcessor().DisplayEcho = true;
            else if (args.ContainsArgument("@off"))
                invoker.GetProcessor().DisplayEcho = false;
            else
            {
                string s = "";
                for (int i = 0; i < args.Count; i++)
                {
                    var x = args.GetArgumentAtPosition(i);
                    if (s == "" || s == null)
                        s = x;
                    else
                        s += $" {x}";
                }
                Console.WriteLine($"{s}");
            }
        }
        else
        {
            //Tell the invoker to throw the command syntax.
            ThrowSyntax = true; //This will display the syntax instead of letting the command continue.
        }
    }

    public override string Syntax() => "[message | <@on | @off>]\n" +
        "@on: Turns input echo message on.\n" +
        "@off: Turns input echo message off.";

    public override CMD.CommandVersion Version() => new CMD.CommandVersion(0, 0, 1, "EXAMPLE");
    }
}
```

Now that we have the command itself setup and ready to use we need to register the command with the command invoker.
In the `Program` class below the set processor values we need to not only register our command but override the existing "Echo" command.
Add the following code: `processor.GetInvoker().Override("echo", new Echo());`. That line of code tells the invoker to remove the existing echo command with the specified name or alias, then replace it with the new command.

To register a command that does not currently exist use the 'register' method `processor.GetInvoker().Register(new Echo());`
To remove a command use the 'unregister' method. `processor.GetInvoker().Unregister(processor.GetInvoker().GetCommand("echo"));`
The above code will have another overload in the future that allows removing the command by name or alias.

Your program class should look like this now that we've added the line to override the echo command.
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
        processor.GetInvoker().Override("echo", new Echo());
    }

    public void Run(string[] args)
    {
        processor.Process();
    }
}
```
That's it. That's all it takes to create a command, your command is ready to use and is already registered.
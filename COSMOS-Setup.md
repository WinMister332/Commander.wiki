## WMCommandFramework setup for COSMOS.
To use WMCommandFramework with COSMOS you need to import the Nuget repository from the Package Manager. In Visual Studio, go up to the menu bar at the top of the window and click 'Project'. In the Project drop down, click 'Manage NuGet Packages' a new tab should appear. In the tab click the 'Browse' tab if it's not already selected. In the search bar type 'WMCommandFramework' and select 'WMCommandFramework.COSMOS'.

Once installed to the project you must implement `using CMD = WMCommandFramework.COSMOS;` into your main Kernel class in-order to use it's functions and methods with COSMOS. Add a property in the Kernel class that can be accessed from an instance of the Kernel class and initialize the property in the 'BeforeRun' method of the Kernel.

Once the 'processor' field has been initialized you can use methods and functions from the 'WMCommandProcessor' starting with the ability to process commands.
First initialize the 'CommandProcessor' then set a message to display when the processor is awaiting input.
```CSharp
public CMD.CommandProcessor processor;

protected override void BeforeRun()
{
    if (processor == null) processor = new CommandProcessor(); //Creates a new instance of the 'CommandProcessor' class.
    processor.Message = new CMD.InputMessage[] { new CMD.InputMessage("Example OS > ") }; //Sets the message to display once the command processor and the processor is awaiting input.
}
```
Next, let's register a command called 'ExampleCommand', once we've registered the command we need to create the class for the command, otherwise we won't be able to use it. In 'BeforeRun()' call the 'CommandInvoker' from the 'CommandProcessor' you need to call the command invoker in-order to register or even use commands. And, a command MUST be registered before it can be used in the console.

Add this to the 'BeforeRun()' method.
```CSharp
processor.GetInvoker().AddCommand(new ExampleCommand()); //This registers the 'ExampleCommand' to the 'CommandInvoker'.
```
Next, we need to create the class for the command we just registered otherwise we'd just get an error claiming the 'ExampleCommand' does not exist.

Firstly create a new class and call it 'ExampleCommand()' then implement the abstract 'Command' class.
```CSharp
public class ExampleCommand : CMD.Command
{

}
```
You will be asked to inherit some properties and methods into your command class, please do so. Now, once you've implemented the 'Command' class and inherited the parent methods and properties your class should look like this.
```CSharp
public class ExampleCommand : CMD.Command
{
    public override string[] Aliases()
    {
        throw new NotImplementedException();
    }

    public override string Description()
    {
        throw new NotImplementedException();
    }

    public override void Invoke(CMD.CommandInvoker invoker, CMD.CommandArgs args)
    {
        throw new NotImplementedException();
    }

    public override string Name()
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
Fill in all the required/inherited values and methods. Once complete add `processor.Process();` in the 'Run()' method of your Kernel in-order to run the command processor.

That's everything that's required to process commands. For more advanced features like arguments, view their respected wiki items.
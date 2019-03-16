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

```

# Simple Command Line Interface with Bridje IoC

Create a new interface for the commands that your application will support.

```java
public interface CliCommand
{
    String getName();

    void execute(String args, CliEnviroment env);

    void printHelp(CliEnviroment env);
}
```

Create a new interface for the execution enviroment.
```java
public interface CliEnviroment
{
    PrintStream getOut();

    InputStream getIn();

    PrintStream getErr();

    String get(String varName);

    void set(String varName, String value);
}
```

Create a new interface for the shell

```java
public interface CliShell
{
    void show(CliEnviroment env);
}
```

This interfaces are goint to at as services for your application, they are all that you need to integrate new funtionality in the cli without toching the code of the main library.


Create a main class for your application

```java
public class Main
{
    public static void main(String[] args)
    {
        CliShell shell = Ioc.context().find(CliShell.class);
    }
}
```

In the previus class we use the Ioc.context().find() method to find an implementation of the CliShell interface that we create previusly. But seens there is no component that implements this interface the shell will be null. to fix this we are goin to create a component that provides the CliShell service.

```java
@Component
public class CliShellImpl implements CliShell
{
    @Override
    public void show(CliEnviroment env)
    {
    }
}
```

Now with this component on the class path of our application web can make use of the CliShell interface because when we try to find the service like this **Ioc.context().find(CliShell.class);** the CliShellImpl is goin to be retreved.

For the program to do someting at all we need to create an implementation of the CliEnviroment interface, to pass to the show method of the CliShell interface. The implementation of the CliEnviroment is not goin to be a component seens the propouse of the interface is to hold the data to the current execution enviroment.

```java
public class SystemCliEnviroment implements CliEnviroment
{
    Map<String,String> vars = new HashMap<>();

    public SystemCliEnviroment()
    {
        vars.put("currentFolder", new File(".").getAbsolutePath());
    }
        
    @Override
    public PrintStream getOut()
    {
        return System.out;
    }

    @Override
    public InputStream getIn()
    {
        return System.in;
    }

    @Override
    public PrintStream getErr()
    {
        return System.err;
    }

    @Override
    public String get(String varName)
    {
        return vars.get(varName);
    }

    @Override
    public void set(String varName, String value)
    {
        vars.put(varName, value);
    }
}
```

The previus class is a very simple implementation of the CliEnviroment interface using the System services for input output.

Now we can modify the main method to call the show method on the CliShell interface.

```java
    public static void main(String[] args)
    {
        CliShell shell = Ioc.context().find(CliShell.class);
        CliEnviroment env = new SystemCliEnviroment();
        shell.show(env);
    }
```

Notice that in this case we are creating the SystemCliEnviroment() by hand.

Now we need to implement the show method of the CliShellImpl component, so it can read the user input and execute the proper command. But what commands? We have any command in our application but we don´t need to know wich commands are goin to be availables for the user to execute we can use the CliCommand interface to find all the commands availables (if any) on the applications class path.

```java
@Component
public class CliShellImpl implements CliShell
{
    @Inject
    private List<CliCommand> commands;

    @Override
    public void show(CliEnviroment env)
    {
    }
}
```

With the @Inject annotation you can inject all the availables components that implements the CliCommand interface into the ClisShellImpl component.

Now we can create a map with the command name as a key and the command it self as the value for using it into the shell execution. For this we are goin to use the javax.annotation.PostConstruct annotation to define an initialization method in the CliShellImpl component.

```java
    @PostConstruct
    protected void init()
    {
        commandsMap = new HashMap<>();
        commands.stream().forEach((c) -> commandsMap.put(c.getName(), c));
    }
```

And now we can implement the show method.

```java
    @Override
    public void show(CliEnviroment env)
    {
        try
        {
            BufferedReader bis = new BufferedReader(new InputStreamReader(env.getIn()));
            String readLine = showPront(env, bis);
            while (!readLine.equalsIgnoreCase("exit"))
            {
                execute(env, readLine);
                readLine = showPront(env, bis);
            }
        }
        catch (IOException ex)
        {
            LOG.log(Level.SEVERE, null, ex);
        }
    }

    private void execute(CliEnviroment env, String line)
    {
        int indexOfSpace = line.indexOf(" ");
        String cmdName;
        String args;
        if(indexOfSpace == -1)
        {
            cmdName = line;
            args = "";
        }
        else
        {
            cmdName = line.substring(0, indexOfSpace);
            args = line.substring(indexOfSpace + 1);
        }
        CliCommand cmd = commandsMap.get(cmdName);
        if(cmd != null)
        {
            cmd.execute(args, env);
        }
        else
        {
            env.getOut().println("Command " + cmdName + " not found.");
        }
    }

    private String showPront(CliEnviroment env, BufferedReader bis) throws IOException
    {
        env.getOut().println();
        env.getOut().print("> ");
        return bis.readLine();
    }
```

The privates execute and showPront methods are helper methods to print the pront and execute a command. Notice that we can find a command by it´s name just by looking into the componentsMap **CliCommand cmd = commandsMap.get(cmdName);**

If you run the application now you will see the pront, but every command you type will result in a **Command not found.**, But to provide new commands all we need to do is create some components that implements the CliCommand interface.

```java
@Component
public class Echo implements CliCommand
{
    @Override
    public String getName()
    {
        return "echo";
    }

    @Override
    public void execute(String args, CliEnviroment env)
    {
        env.getOut().println(args);
    }

    @Override
    public void printHelp(CliEnviroment env)
    {
        env.getOut().println("USSAGE:");
        env.getOut().println("\techo args");
    }
}
```

The previus class is a the echo command, it´s pritty simple it only prints out the argument. Now lets create a ls command for file listing.

```java
@Component
public class Ls implements CliCommand
{
    @Override
    public String getName()
    {
        return "ls";
    }

    @Override
    public void execute(String args, CliEnviroment env)
    {
        File f = new File(env.get("currentFolder"));
        String[] childs = f.list();
        for (String child : childs)
        {
            env.getOut().print("\t");
            env.getOut().println(child);
        }
    }

    @Override
    public void printHelp(CliEnviroment env)
    {
        env.getOut().println("USSAGE:");
        env.getOut().println("\tls");
    }
    
}
```

and finally a help command.

```java
@Component
public class Help implements CliCommand
{
    @Inject
    private CliCommand[] commands;

    @Override
    public String getName()
    {
        return "help";
    }

    @Override
    public void execute(String args, CliEnviroment env)
    {
        if(args.isEmpty())
        {
            for (CliCommand command : commands)
            {
                env.getOut().println(command.getName());
            }
        }
        else
        {
            for (CliCommand command : commands)
            {
                if(command.getName().equals(args))
                {
                    command.printHelp(env);
                    return;
                }
            }
            env.getOut().append("Command not found.");
        }
    }

    @Override
    public void printHelp(CliEnviroment env)
    {
        env.getOut().println("USSAGE:");
        env.getOut().println("\thelp [command]");
    }
}
```

as you can see you can implement new commands into the shell in a very simple way, you just create a class that implements the CliCommand interfaces and mark it as a component with the @Component annotation. the CliShellImpl component will get all of this commands and made then availables to the user. The help command even make use of the inject funtionality to get all the availables commands including itself to print the names of all of then to the user.

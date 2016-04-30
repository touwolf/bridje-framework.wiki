
# Simple configuration with bridje vfs

Bridje VFS API allows you to mount several folders in the same virtual folder, so you may see the file system as one unit instead of need to look for the files at diferent locations, this tutorial will show how to mount folders into the vfs and lookup for especific files.

First create a folder **etc** in you **user.home**, and in it create a new **somecfg.properties** file.

```
var2=othername
```

In your folder that your projects runs create a new **etc** folder and another properties file **somecfg1.properties**

Now in your main method lets mount thees two folders in the etc path.

```java
public class Main
{
    public static void main(String[] args) throws IOException
    {
        VfsSource homeEtc = new FileVfsSource(new File(System.getProperty("user.home") + "/etc"));
        VfsSource etc = new FileVfsSource(new File("./etc"));
        VfsService vfs = Ioc.context().find(VfsService.class);
        vfs.mount(new Path("/etc"), homeEtc);
        vfs.mount(new Path("/etc"), etc);
    }
}
```

Now we have the etc folder setup for our project, we can try to find the configurations files that we need and read they into objects.

This code will find the **somecfg1.properties** file that is located in the current folder.
```java
        VirtualFile somecfg1 = vfs.findFile("etc/somecfg1.properties");
        Properties prop = new Properties();
        try(InputStream is = somecfg1.open())
        {
            prop.load(is);
        }
        String var1 = prop.getProperty("var1");
        System.out.println(var1);
```
This code will find the **somecfg.properties** file that is located in the user home directory.

```java
        VirtualFile somecfg = vfs.findFile("etc/somecfg.properties");
        prop = new Properties();
        try(InputStream is = somecfg.open())
        {
            prop.load(is);
        }
        String var2 = prop.getProperty("var2");
        System.out.println(var2);
```

The complete example is like this.

```java
public class Main
{
    public static void main(String[] args) throws IOException
    {
        VfsSource homeEtc = new FileVfsSource(new File(System.getProperty("user.home") + "/etc"));
        VfsSource etc = new FileVfsSource(new File("./etc"));
        VfsService vfs = Ioc.context().find(VfsService.class);
        vfs.mount(new Path("/etc"), homeEtc);
        vfs.mount(new Path("/etc"), etc);

        VirtualFile somecfg1 = vfs.findFile("etc/somecfg1.properties");
        Properties prop = new Properties();
        try(InputStream is = somecfg1.open())
        {
            prop.load(is);
        }
        String var1 = prop.getProperty("var1");
        System.out.println(var1);
        
        VirtualFile somecfg = vfs.findFile("etc/somecfg.properties");
        prop = new Properties();
        try(InputStream is = somecfg.open())
        {
            prop.load(is);
        }
        String var2 = prop.getProperty("var2");
        System.out.println(var2);
    }
    
}
```
# Introduction

Bridje Cfg can be used with maven from central repository.

```xml
    <dependencies>
        ....
        <dependency>
            <groupId>org.bridje</groupId>
            <artifactId>bridje-cfg</artifactId>
            <version>0.1.5-1</version>
        </dependency>
        ....
    </dependencies>
```

## Basic Concepts

**Bridje Cfg** provides a way to define and find configuration for other bridje APIs and for your application. With this service you can:

 * Define the configuration your application needs in the form of Java classes. (see Configuration Classes)
 * Define how this configuration classes will be written or read from the store. (see Configuration Adapters)
 * Define where this configuration classes will be stored. (see Configuration Repositories)

## ConfigService
If you have a configuration class like this:
```java

import javax.xml.bind.annotation.XmlRootElement;
import org.bridje.core.cfg.Configuration;
import org.bridje.core.cfg.XmlConfigAdapter;

@Configuration(XmlConfigAdapter.class)
@XmlRootElement
public class ServerConfig
{
    private String host;
    
    private int port;

    public String getName() { return name; }

    public void setName(String name) { this.name = name; }

    public int getPort() { return port; }

    public void setPort(int port) { this.port = port; }
}
```

You can get an instance of this class with the user configuration in it by using the ConfigService interface with the Ioc framework.

```java
ConfigService configServ = Ioc.context().find(ConfigService.class);
ServerConfig serverCfg = configServ.findConfig(ServerConfig.class);
....
// do something with serverCfg
....
```
You can also inject the configServ as any other component.
```java
public class MyServer
{
    @Inject
    private ConfigService configServ;
    
    @PostConstruct
    public void init()
    {
        ServerConfig serverCfg = configServ.findConfig(ServerConfig.class);
        // do something with serverCfg
    }
}
```

## Configuration Classes
A configuration class is a class you define in your project that holds the configuration data your application needs.
Configuration classes need to have the @Configuration annotation which defines the adapter it must use to read and write the configuration from the repository. 

```java
import org.bridje.core.cfg.Configuration;
import org.bridje.core.cfg.XmlConfigAdapter;

// User @Configuration(MyAdapter.class) to defines which adapter this class must use.
@Configuration(XmlConfigAdapter.class)
// Add any other annotation needed for this configuration class Ex: @XmlRootElement for the XmlConfigAdapter
@XmlRootElement
public class MyConfig
{
    // put your fields, getters and setters for this configuration.
}
```

## Configuration Adapters
Configuration Adapters are the way you specify how the configuration classes are to be read and written from/to the configuration repositories, Bridje Cfg comes with an adapter, the XmlConfigAdapter which will marshall/unmarshall configuration objects using the JAXB API. You can define your own adapters like this.

```java
import org.bridje.core.cfg.ConfigurationAdapter

@Component
public class PropertiesAdapter implements ConfigurationAdapter
{
    @Override
    public String findFileName(String name, Class<?> cls)
    {
        //The adapter must attach the file extension to the end of the given name.
        return name + ".properties";
    }

    @Override
    public String findDefaultFileName(Class<?> cls)
    {
        //The adapter must obtain the default name and extension for the given configuration class
        return cls.getSimpleName().toLowerCase() + ".properties";
    }

    @Override
    public void write(Object newConfig, Writer writer) throws IOException
    {
        try
        {
            //Write the newConfig object to the writer here.
        }
        catch (JAXBException ex)
        {
            throw new IOException(ex.getMessage(), ex);
        }
    }

    @Override
    public Object read(Class<?> cls, Reader reader) throws IOException
    {
        try
        {
            //Create a new object of cls class here and read his values from the reader.
            Object result = ...
            return result;
        }
        catch (JAXBException ex)
        {
            throw new IOException(ex.getMessage(), ex);
        }
    }
}
```

To use this adapter you must specify it in the @Configuration annotation like this

```java
@Configuration(PropertiesAdapter.class)
public class MyConfig
{
.....
}
```

## Configuration Repositories
Configuration Repositories defines where the configuration files are, and the priority they have over other files with the same configuration. You can provide new repositories with will be ordered by priority in order to provide new locations of where the configuration files are.

```java
@Component
public class MyFolderRepository implements ConfigRepository
{
    @Override
    public Reader findConfig(String configName) throws IOException
    {
        File f = new File("/etc/myapp/" + configName);
        if(f.exists())
        {
            return new FileReader(f);
        }
    }

    @Override
    public Writer saveConfig(String configName) throws IOException
    {
        //You can return a FileWriter here to allow configuration saving capabilities in this repository.
        return null;
    }

    @Override
    public boolean canSave()
    {
        //Return true if you plan to allow saving capabilities on this repository.
        return false;
    }
}
```
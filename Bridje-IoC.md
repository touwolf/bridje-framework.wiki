# Introduction
## Components
Bridje IoC manages the concept of components, A component is a java class annotated with the @Component annotation, Bridje IoC will instantiate this class for you when it is required. A component class may be declared as public, but if you desire to hide the class from other package it may be declared as package private too. A Bridje IoC component looks like this.
```java
import org.bridje.ioc.Component;

@Component
class MyComponent
{
}
```

## Components Injection
Components can depend on other components, when this is the case Bridje IoC will inject the dependencies so you dont have to worry about it. For this propouse we use the @Inject annotation like this.
```java
import org.bridje.ioc.Component;
import org.bridje.ioc.Inject;

@Component
class OtherComponent
{
    @Inject
    private MyComponent myComp;
}
```

## Ioc.context().find
The components you declare will never be created until it is needed. So from any program to do something with components a least one component must be obtained through the Ioc.context().find() method like this.
```java
import org.bridje.ioc.Ioc;

public class Main
{
    public static void main(String[] args)
    {
        Ioc.context().find(MyComponent.class);
    }
}
```

## Initialization
When a component is created sometimes you´ll need to do some work with it upon inisialitation, this can be done with the PostConstruct java standard annotation.
```java
import org.bridje.ioc.Component;
import org.bridje.ioc.Inject;

@Component
class OtherComponent
{
    @Inject
    private MyComponent myComp;

    @PostConstruct
    public void init()
    {
        myComp.doSomething();
    }
}
```

You should use the PostConstruct annotation for components initialization becouse withing the constructor the dependencies are not alrready injected.
```java
import org.bridje.ioc.Component;
import org.bridje.ioc.Inject;

@Component
class OtherComponent
{
    @Inject
    private MyComponent myComp;

    public OtherComponent()
    {
        // myComp will be null here. as the object is being created.
    }
}
```
All components must have a default constructor otherwise the component cannot be created. The framework will treat any component without a default constructor as if it does not exists.

```java
import org.bridje.ioc.Component;
import org.bridje.ioc.Inject;

@Component
class OtherComponent
{
    public OtherComponent(String str)
    {
        // This component cannot be created as it does not have a default constructor, a call to
        // Ioc.context().find(OtherComponent.class) will result in null
        // And injection will not work either @Inject OtherComponent comp; will result in null as well.
    }
}
```

# Services

A service in Bridje IoC is nothing else than a class or generic type used to inject components that extends from or implement it. If a component extens form a class or implements an interface, it is said that the component provides that service.

```java
public interface MyService
{
    void doSomething();
}

@Component
class MyComponent implements MyService
{
    @Override
    public void doSomething()
    {
        System.out.println("doing something");
    }
}
```

In this case the MyComponent component provides the MyService interface, what this means is that you can inject MyService in any other component without need to know that MyComponent class even exist.
```java
@Component
class OtherComponent
{
    @Inject
    private MyService serv;

    @PostConstruct
    public void init()
    {
        serv.doSomething();
    }
}
```
The purpose of Bridje IoC to provide this kind of behavior of loose coupling . So you can write components depends on the specifications and not the implementation.

## Generic Services
Services can be generic types and Bridje IoC will take notice of this, so you can have something like this.
```java
public interface MyService<T>
{
    void doSomething(T data);
}

@Component
class MyComponent implements MyService<String>
{
    @Override
    public void doSomething(String data)
    {
        System.out.println("doing something with " + data);
    }
}

@Component
class OtherComponent
{
    @Inject
    private MyService<String> serv;

    @PostConstruct
    public void init()
    {
        serv.doSomething("Bridje IoC Framework");
    }
}
```

The generic type may be as complex as you like. Here are some examples of what type of service you may declare.

MyService with String array
```java
class PrintAllStringComponent implements MyService<String[]>
....
@Inject
private MyService<String[]> serv;

```

MyService with String list
```java
class PrintStringListComponent implements MyService<List<String>>
....
@Inject
private MyService<List<String>> serv;

```

MyService with some interface called Repository of User class
```java
class UserRepositoryServicesComponent implements MyService<Repository<User>>
....
@Inject
private MyService<Repository<User>> serv;

```

## Injecting multiple services implementations
Multiple components may implement the same service, you can then inject all of then like this.
```java
public interface MyService

@Component
class MyComponent1 implements MyService

@Component
class MyComponent2 implements MyService

@Inject
private Service[] serv;
// or with list
@Inject
private List<Service> serv;
// or with set
@Inject
private Set<Service> serv;

```
## Component priority
In this case the framework will inject MyComponent1 and MyComponent2 on the serv field. you can then used as you like, iterate, add, remove, etc. The order will not be defined in this example, but if the components nned to be in especific order the must especify it's priorities, like this.
```java
@Component
@Priority(1)
class MyComponent1 implements MyService

@Component
@Priority(2)
class MyComponent2 implements MyService

```

A lower priority number means a higher priority component, in this example MyComponent1 will be injected before the MyComponent2, if priority annotation is not present then the default priority is Integer.MAX_VALUE, wich means that the components with no priority will be the last to be injected.
If you have several components implementing the same service and you like to inject only one, then only the higher priority component will be injected, if several components have the same priority the injected component is not determined. this means that if you must especify the priority of the component to a lower number than the other components providing the same service if you what this component to be the default one for that service.

# Contexts

Al the work of the frameworks happeds in a context, a context is the container in wich components are created an mapped to each other. the default context is named the APPLICATION context and it can be obtained with the Ioc.context() method.
```java
IocContext appContext = Ioc.context();
```

The context may be injected also on any component like this.
```java
@Component
class MyComponent
{
    @Inject
    private IocContext appContext;
}

```

## Scopes and Child Contexts
All context have scope, the scope determines witch components the context may handle, the default context is the APPLICATION scope context, only one APPLICATION context may exists as there is no way to create another. but you may create as many scopes as you whant, and as many context as you whant for this scopes. 

The @Component annotation can especify on witch scope this component must be created.
```java
@Component(scope = "SOMESCOPE")
class SomeComponent
```

This component will not be available from the APPLICATION scope context. witch means that a child context must be created with the SOMESCOPE scope, as this.

```java
IocContext childContext = Ioc.context().createChildContext("SOMESCOPE");
// or
@Inject
private IocContext appContext;
....
IocContext childContext = appContext.createChildContext("SOMESCOPE");
....
SomeComponent someComp = childContext.find(SomeComponent.class);
```


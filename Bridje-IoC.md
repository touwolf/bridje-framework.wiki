# Introduction

Bridje IoC manages the concept of components, A component is a java class annotated with the @Component annotation, Bridje IoC will instantiate this class for you when it is required. A component class may be declared as public, but if you desire to hide the class from other package it may be declared as package private too. A Bridje IoC component looks like this.
```java
import org.bridje.ioc.Component;

@Component
class MyComponent
{
}
```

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

The propouse of Bridje IoC is to provide this kine of loose couple behavior. So you can write components that depends on specifications and not on implementations.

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

# Introduction

Bridje IoC manages the concept of components, A component is a java class annotated with the @Component annotation, Bridje IoC will instantiate this class for you when it is required. A component class may be declared as public, but if you desire to hide the class from other package it may be declared as package private too. A Bridje IoC component looks like this.
```java
package ....

import org.bridje.ioc.Component;

@Component
class MyComponent
{
}
```
Components can depend on other components, when this is the case Bridje IoC will inject the dependencies so you dont have to worry about it. For this propouse we use the @Inject annotation like this.
```java
package ....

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
package ....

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
package ....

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

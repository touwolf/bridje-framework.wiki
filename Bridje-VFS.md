# Introduction

Bridje VFS can be used with maven from central repository.

```xml
    <dependencies>
        ....
        <dependency>
            <groupId>org.bridje</groupId>
            <artifactId>bridje-vfs</artifactId>
            <version>0.2.3</version>
        </dependency>
        ....
    </dependencies>
```
This pages explains the basic concepts of **Bridje VFS** if you whant a quickstart guide you can checkout the tutorials.

- [[Tutorial 1|Bridje-VFS-Tut1]] VFS Basics

**Bridje VFS** provides a unified file tree for the framework and your application. Instead of working with physical files directly you can mount folders and class path resources into any path you whant inside the VFS tree and then others components can pull the information from there.

## Mounting Folders and classpath resources.

Mounting folders into the VFS tree is easy you here is an example.

```java
Ioc.context().find(VfsService.class).mountFile("/path/to/virtual/folder", new File("some/physical/folder"));
```

After this you can access the content of **some/physical/folder** like if it is in the **/path/to/virtual/folder** path.

## Finding files and folders.

TODO

## Navigating the VFS tree.

TODO

## Reading files into classes.

TODO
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

Mounting folders into the VFS tree is easy you here is an example:

```java
Ioc.context().find(VfsService.class).mountFile("/path/to/virtual/folder", new File("some/physical/folder"));
```

After this you can access the content of **some/physical/folder** like if it is in the **/path/to/virtual/folder** path.

## Finding files and folders.

If you want to find a folder inside of the VFS tree, then you can make it out of the following way:

```java
  VFolder f = Ioc.context().find(VfsService.class).findFolder(folderpath);   //folderpath is a string param, represent the path to the folder. 
```

This action return **VFolder** object  as a result of the quest.

If you want to find a file inside of the VFS tree, then you can make it out of the following way:

```java
  VFile f = Ioc.context().find(VfsService.class).findFile(filepath);   //filepath is a string param, represent the path to the folder. 
```

This action return **VFile** object  as a result of the quest.


## Navigating the VFS tree.

TODO

## Reading files into classes.

If you want to read any file inside of the VFS tree, then you can make it out of the following way:

```java
  resultCls f = Ioc.context().find(VfsService.class).readFile(filepath, resultCls.class);    //filepath is a string param, represent the path to the file, and resultCls represent result class that the files need to be parsed to. This action return the file founded or null if it does not exists.  
  System.out.println(f.property1);                                                          //Acceding to a property of f object that belong resultCls class.
  
```

If you want to write object content inside any file of the VFS tree, then you make it out of the following way:

```java
  Ioc.context().find(VfsService.class).writeFile(filepath, objectcontent);    //filepath is a string param, represent the path to the file, and objectcontent represent the object content that we want to write inside of the file.  
                                         
  
```



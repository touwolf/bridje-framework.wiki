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

Let's suppose that our application needs to interact with a set of folders in run time. We will make use of **Bridje VFS** to create a tree united of the file that you contain these folders. We are going to suppose that our folder of resources is the following:

 resources
   |_other
   |   |_level1 
   |   |   |_file1.txt
   |   |_file.txt
   |
   |_vfs
      |_classpath-sources.properties  
 
 We will make out all of the operations of **Bridje VFS** with this tree.
	  
   
## Mounting Folders and classpath resources.

Mounting folders into the VFS tree is easy you here is an example:

```java
Ioc.context().find(VfsService.class).mountFile("/path/to/virtual/resources", new File("some/physical/resources"));
```

After this you can access the content of **some/physical/resources** like if it is in the **/path/to/virtual/resources** path.


## Finding files and folders.

If you want to find a folder inside of the VFS tree, then you can make it out of the following way:

```java
  VFolder f = Ioc.context().find(VfsService.class).findFolder("/path/to/virtual/resources/other/level1"); //finding level1 folder   
```

This action return **VFolder** object  as a result of the quest. Let's suppose that we want to access the childs folders of any folder, in this case we will examine the folder **"/path/to/virtual/resources/other"**.

First we searched the folder.

```java
  VFolder f = Ioc.context().find(VfsService.class).findFolder("/path/to/virtual/resources/other"); //finding **other** folder

  List<VFolder> folds = folder.listFolders("*");      //This action return a List of VFolders representing the child folders of this folder, the param represent the regular expression to match the child folders relative path.
   
```

  In this case return the level1 folder, we can use anyone regular expression for the quest. 
  
  Let's suppose that we want to find all of the files of this folder with extension .txt.
  
  ```java
  VFolder f = Ioc.context().find(VfsService.class).findFolder("/path/to/virtual/resources/other"); //finding **other** folder

  List<VFile> files = folder.listFiles("*.txt");      //This action return a List of VFile representing the child files of this folder.
      
  
```
  
  In this case return the **file.txt** file.  We can utilize complex regular expressions in the quests with the methods (**listFolders**, **listFiles**).



If you want to find a file inside of the VFS tree, then you can make it out of the following way:

```java
  VFile f = Ioc.context().find(VfsService.class).findFile("/path/to/virtual/resources/other/file1.txt");  //finding file1.txt file 
```

This action return **VFile** object  as a result of the quest.




## Reading files into classes.

If you want to read any file inside of the VFS tree, then you can make it out of the following way:
  
  
```java

  try {
   Properties f = Ioc.context().find(VfsService.class).readFile("/path/to/virtual/resources/vfs/classpath-sources.properties", Properties.class);    // Reading  classpath-sources.properties, this file contain classpath sources.
   System.out.println(f.getProperty("/other"));                                                                                                      // We want to know the complete path of (/other), this action return (/resources/other)
  }catch (IOException e) {
    System.out.println(e.getMessage()); 
  } 
  
```
  
 

If you want to write object content inside any file of the VFS tree, then you make it out of the following way:

```java
  
  Properties prop = new Properties();
  prop.put("/level1", "/resources/other/level1"); 
  
  try {
   Ioc.context().find(VfsService.class).writeFile("/path/to/virtual/resources/vfs/classpath-sources.properties", prop);    //Writing inside classpath-sources.properties. We created one new classpath source (/level1).  
  }catch(IOException e) {
    System.out.println(e.getMessage()); 
  } 
  
```



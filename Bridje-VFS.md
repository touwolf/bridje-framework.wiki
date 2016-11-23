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

```
 resources
   |_other
   |   |_level1 
   |   |   |_file1.txt
   |   |   |-file2.txt 
   |   |_file.txt
   |   |
   |   |-level2
   |   |-level3
   |	   
   |_other1
      |_file.properties  
```

 
 We will make out all of the operations of **Bridje VFS** with this tree.
	  
   
## Mounting Folders and classpath resources.

Mounting folders into the **VFS tree** is easy you here is an example:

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

  List<VFolder> folds = f.listFolders("*1");      //This action return a List of VFolders representing the child folders of this folder, the param represent the regular expression to match the child folders relative path.
   
```

In this case return the **level1** folder, we can use anyone regular expression for the quest. 
  
Let's suppose that we want to find all of the files of this folder with extension .txt.
  
  ```java
  VFolder f = Ioc.context().find(VfsService.class).findFolder("/path/to/virtual/resources/other/level1"); //finding **level1** folder

  List<VFile> files = f.listFiles("*.txt");      //This action return a List of VFile representing the child files of this folder.
  ```
  
In this case return the **file1.txt** and **file2.txt** file.  We can utilize complex regular expressions in the quests with the methods (**listFolders**, **listFiles**).


If you want to find a file inside of the VFS tree, then you can make it out of the following way:

```java
  VFile f = Ioc.context().find(VfsService.class).findFile("/path/to/virtual/resources/other/file1.txt");  //finding file1.txt file 
```

This action return **VFile** object  as a result of the quest.


## Creating folders and files.

if you want to create a new folder, then you can make it out of the following way:

```java
    
	try {
     VFolder f = Ioc.context().find(VfsService.class).mkDir("/path/to/virtual/resources/folder");
        
    } catch (IOException e) {
     System.out.println(e.getMessage());
    }
```

if you want to create a new file, then you can make it out of the following way:

```java
    
	try {
     VFile f = Ioc.context().find(VfsService.class).createNewFile("/path/to/virtual/resources/folder/file.txt");
        
    } catch (IOException e) {
     System.out.println(e.getMessage());
    }
```

##Moving, copying, and deleting files.

if you want to copy a file to another path, then you can make it out of the following way:

```java
    
	VFile f = Ioc.context().find(VfsService.class).findFile("/path/to/virtual/resources/folder/file.txt");   //file that we will copy 
    VFolder fold = Ioc.context().find(VfsService.class).findFolder("/path/to/virtual/resources/other");      //Folder final destination
            
    try {
      f.copyTo(fold);
    } catch (Exception e) {
      System.out.println(e.getMessage());  
    }
```

Now we will move a file to another path:

```java
    
	VFile f = Ioc.context().find(VfsService.class).findFile("/path/to/virtual/resources/folder/file.txt");     //file that we will move 
    VFolder fold = Ioc.context().find(VfsService.class).findFolder("/path/to/virtual/resources/other/level1"); //Folder final destination
            
    try {
      f.moveTo(fold);
    } catch (Exception e) {
      System.out.println(e.getMessage());  
    }
```

Now we will delete a file:

```java
    
	VFile f = Ioc.context().find(VfsService.class).findFile("/path/to/virtual/resources/other/level1/file.txt");   //file that we will delete 
             
    try {
      f.delete();
    } catch (Exception e) {
      System.out.println(e.getMessage());  
    }
```


## Reading files into classes.

If you want to read any file inside of the VFS tree, then you can make it out of the following way:
  
  
```java

  try {
   Properties f = Ioc.context().find(VfsService.class).readFile("/path/to/virtual/resources/other1/file.properties", Properties.class);    // Reading  file.properties. The second parameter is the result class that the files need to be parsed to.
   System.out.println(f.getProperty("prop1"));                                                                                         //  Return the value of property prop1
  }catch (IOException e) {
    System.out.println(e.getMessage()); 
  } 
  
```

##Reading files with InputStream class.
 
 ```java

  try {
    VFile f = Ioc.context().find(VfsService.class).findFile("/path/to/virtual/resources/other/level1/file1.txt");
    InputStream input = f.openForRead();
    DataInputStream data = new DataInputStream(input);
    System.out.println(data.readLine());        //Print text content of file1.txt                                                                     
    data.close();
  }catch(IOException e) {
    System.out.println(e.getMessage()); 
  } 
  
```

##Reading **MultiVFile files**.

Let's suppose the following situation.

We want to mount the folder resources and the following folder in the VFS:

```
 resources1
   |	   
   |_other1
      |_file.properties  
```

Now we want to read the file **file.properties**, as you find this file in several sources **(/resources/other1/file.properties, /resources1/other1/file.properties)** , it is considered that he is a **MultiVfile**.  

Let's see the code:

```java

 Ioc.context().find(VfsService.class).mountFile("/path/to/virtual/resources", new File("some/physical/resources"));
 Ioc.context().find(VfsService.class).mountFile("/path/to/virtual/resources", new File("some/physical/resources1"));

 try {
   List<Properties> list = Ioc.context().find(VfsService.class).readAllFiles("/path/to/virtual/resources/other1/file.properties", Properties.class); //Return a list with the readings of all of the files. 
   
   /**
     * Finds the virtual file by the given path. And reads it content to a new
     * instance of the result class, if the file is a MultiVFile it reads the
     * content of all the files represented by it.
    */   
 
 } catch (IOException e) {
   System.out.println(e.getMessage());
 }
  
```
 

  
## Writing object content inside any file. 

If you want to write object content inside any file of the VFS tree, then you make it out of the following way:

```java
  
  Properties prop = new Properties();
  prop.put("prop2", "Value2"); 
  
  try {
   Ioc.context().find(VfsService.class).writeFile("/path/to/virtual/resources/other1/file.properties", prop);    //Writing inside file.properties prop2 property.  
  }catch(IOException e) {
    System.out.println(e.getMessage()); 
  } 
  
```

##Writing files with OutputStream:

```java
   
   try {
     VFile f = Ioc.context().find(VfsService.class).findFile("/path/to/virtual/resources/other/level1/file2.txt");
     OutputStream output = f.openForWrite();
     DataOutputStream data = new DataOutputStream(output);
     data.writeChars("Text content of file");                 //Write text content to file2.txt.         
     data.close();
    }catch(IOException e) {
     System.out.println(e.getMessage()); 
    } 
	
```		


## Creating and writing object content at the same time.

```java   
  Properties prop = new Properties();
  prop.put("prop3", "Value3"); 
  
  try {
   Ioc.context().find(VfsService.class).createAndWriteNewFile("E:\\virtualresources\\other1\\file1.properties", prop);    //Creating and Writing inside file1.properties at the same time.  
  }catch(IOException e) {
   System.out.println(e.getMessage()); 
  } 
```






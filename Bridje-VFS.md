# Introduction

Bridje VFS can be used with maven from central repository.

```xml
    <dependencies>
        ....
        <dependency>
            <groupId>org.bridje</groupId>
            <artifactId>bridje-vfs</artifactId>
            <version>0.3.0</version>
        </dependency>
        ....
    </dependencies>
```
This pages explains the basic concepts of **Bridje VFS** 

**Bridje VFS** provides a unified file tree for the framework and your application. Instead of working with physical files directly you can mount folders and class path resources into any path you whant inside the VFS tree and then others components can pull the information from there.

**Bridje VFS** is **NOT a full file system implementation**, nor is it intention to be, this API provides merly the tools to access a unified files tree that is assamble from real file system. In other words **Bridje VFS** is just a layer for several sources to converge into one big files and folders hierarchy. The main goal of this API is the convinient access and the flexibility of such virtual tree of files and folders.

## VFiles

Virtual Files **VFile** are the basic entity of the API, The VFile class is similar to the java.io.File class. You can create a VFile just by specifiying the path for it.

```java
      VFile file = new VFile("/path/to/virtual/resources");
```

VFiles can either be folders or files, they even may not exists, so the VFile class provides convinient methods to test all this conditions.

```java
        VFile f = new VFile("/some/path");
        if(f.exists()) System.out.println("the file exists");
        if(f.isFile()) System.out.println("is a file");
        if(f.isDirectory()) System.out.println("is a directory");
```

## Mounting Folders and classpath resources.

The files tree that this API provides is constructed out of real file system, the mount funtionality, that all VFile objects have is the way add file hierarchies to the main tree.

```java
      VFile file = new VFile("/path/to/virtual/resources");
      file.mount(new FileSource(new File("some/physical/resources")));
```

The mount method accepts a instances of the VfsSource class witch is the base interface for all file sources. Any one can implemente this interface and pass an instance to it to the mount method. **Bridje VFS** in particular provides two of then, the FileSource and the CpSource. Both of this sources provide access to diferent file systems.

 * FileSource is used to mount standard java.io.File instances into the hierarchy.
 * CpSource is used to mount classpath base resources into the hierarchy. This is resources that exists withing the classpath of the application, and can be access with a ClassLoader, as java standards dictate.

## Finding files and folders.

If you want to find a file inside of the VFS tree, then you can make it out of the following way:

```java
    try {
      VFile file = new VFile("/path/to/virtual/resources");             
      file.mount(new FileSource(new File("some/physical/resources")));
				  
	  VFile[] list = file.search(new GlobExpr("**/other1/file.txt"));  //return array of VFile object, in this case return one element as  result of the quest (**"/path/to/virtual/resources/other/file.txt"**)  
	  /**
       *  new GlobExpr(expre)   expre param represent the regular expression that we utilized to do the quest in the path(**"/path/to/virtual/resources"**) 
      */
		  
	  VFile[] list1 = file.search(new GlobExpr("*txt"));            //return array of VFile object, in this case return all files with .txt extension.
       /**
        *   list1 contain one element, represent in this case **"/path/to/virtual/resources/file.txt"**
       */		

      VFile[] list2 = file.search(new GlobExpr("/*/*"));   	
       /**
        *  list2 contain two elements, they represent in this case **""/path/to/virtual/resources/other/file.txt"** and **""/path/to/virtual/resources/other1/file.properties"**.
        *  We can do any quest utilizing this regular expression.
       */		  
           
    } catch (Exception e) {
      System.out.println(e.getMessage());
    }

     
```


## Creating folders and files.

if you want to create a new folder, then you can make it out of the following way:

```java
    
	try {
      VFile file = new VFile("/path/to/virtual/resources");             
      file.mount(new FileSource(new File("some/physical/resources")));
	  
	  VFile file1 = new VFile("/path/to/virtual/resources/newfolder");   //Creating **"/path/to/virtual/resources/newfolder"** folder.
      file1.mkdir();
	  
	  
    } catch (Exception e) {
      System.out.println(e.getMessage());
    }
```

if you want to create a new file, then you can make it out of the following way:

```java
    
	try {
      VFile file = new VFile("/path/to/virtual/resources");             
      file.mount(new FileSource(new File("some/physical/resources")));
		  
	  VFile file1 = new VFile("/path/to/virtual/resources/newfile.txt");   //Creating **"/path/to/virtual/resources/newfile.txt"** file.
      file1.createNewFile();
	  
	  
    } catch (Exception e) {
      System.out.println(e.getMessage());
    }
```


##Another operations.

```java
    
	try {
      VFile file = new VFile("/path/to/virtual/resources");             
      file.mount(new FileSource(new File("some/physical/resources")));
		  
	  VFile[] list = file.listFiles();              //list all files and folder of **"/path/to/virtual/resources"**
	  
	  /**
	  * In this case return the following folders and files:
	  *  "/path/to/virtual/resources/other"
	  *  "/path/to/virtual/resources/file.txt"
	  *  "/path/to/virtual/resources/other1"
	  */
          
      for (VFile vFile : list) {
       
        if(vFile.isDirectory()){                   //return true if VFile object represent a folder   
          System.out.println("This vFile object represent a folder");  
        };
                
        if(vFile.isFile()){                        //return true if VFile object represent a file
          System.out.println("This vFile object represent a file");  
        };
        
      }
    } catch (Exception e) {
      System.out.println(e.getMessage());
    }
```


##Reading files with InputStream class.
 
 ```java

  try {
    
	 VFile file = new VFile("/path/to/virtual/resources");             
     file.mount(new FileSource(new File("some/physical/resources")));
	 
	 VFile[] files = file.search(new GlobExpr("/other/file.txt"));
                              
     for (VFile vFile : files) {
        if(vFile.canRead()){             //Return true if you can read this file.
          InputStream input = Ioc.context().find(VfsService.class).openForRead(vFile.getPath());
          DataInputStream data = new DataInputStream(input);
          System.out.println(data.readLine());        //Print text content of file.txt 
          data.close();
        }
                
     }
	 
  }catch(Exception e) {
    System.out.println(e.getMessage()); 
  } 
  
```


##Writing files with OutputStream:

```java
   
   try {
   
    VFile file = new VFile("/path/to/virtual/resources");             
    file.mount(new FileSource(new File("some/physical/resources")));
	 
    VFile[] files = file.search(new GlobExpr("/other/level1/file1.txt"));  
     
	for (VFile vFile : files) {
       if(vFile.canWrite()){             //Return true if you can write this file.
         OutputStream output = Ioc.context().find(VfsService.class).openForWrite(vFile.getPath());
         DataOutputStream data = new DataOutputStream(output);
         data.writeChars("Text content of file1 ok");                 //Write text content to file1.txt. 
         data.close();
        }
                
     }
    }catch(Exception e) {
     System.out.println(e.getMessage()); 
    } 
	
```		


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
   |-file.txt	   
   |_other1
      |_file.properties  
```

 
 We will make out all of the operations of **Bridje VFS** with this tree.
	  
   
## Mounting Folders and classpath resources.

Mounting folders into the **VFS tree** is easy you here is an example:

```java
    try {
      VFile file = new VFile("/path/to/virtual/resources");             
      file.mount(new FileSource(new File("some/physical/resources")));
    } catch (Exception e) {
      System.out.println(e.getMessage());
    }

```

After this you can access the content of **some/physical/resources** like if it is in the **/path/to/virtual/resources** path.

## Finding files and folders.

If you want to find a file inside of the VFS tree, then you can make it out of the following way:

```java
    try {
      VFile file = new VFile("/path/to/virtual/resources");             
      file.mount(new FileSource(new File("some/physical/resources")));
				  
	  VFile[] list = file.search(new GlobExpr("/other/file.txt"));  //return array of VFile object, in this case return one element as  result of the quest (**"/path/to/virtual/resources/other/file.txt"**)  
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


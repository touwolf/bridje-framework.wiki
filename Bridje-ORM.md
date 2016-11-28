# Introduction

**Bridje ORM** is a Hibernate, JPA like Object Relational Mapping framework for Bridje, it can be used with maven from central repository.

```xml
    <dependencies>
        ....
        <dependency>
            <groupId>org.bridje</groupId>
            <artifactId>bridje-orm</artifactId>
            <version>0.3.0</version>
        </dependency>
        ....
    </dependencies>
```
# Entitys

**Bridje ORM** use entitys as the mapping concepts of database tables in your code. Entitys has fields that can be mapped to
table columns, and relations for mapping foreign keys. 

Let's suppose that we have two related tables **(users, groups)**, an user belongs to a group and the groups can have many users. We have to create two entities **(Group, User)**, Then let's look at the code:

First we created Group entity.

```java
@Entity(table = "groups")     //entity for groups table. 
public class Group
{

    @DbObject
    public static Table<Group> TABLE;                   //Identifying the type of the entity that the table is mapped to (Group).

    @DbObject("id")
    public static TableNumberColumn<Group, Integer> ID; //This field represents the name of the java field that corresponds to the injected TableColumn(id), it is a numerical column. 

    @DbObject("name")
    public static TableStringColumn<Group> NAME;        //This field represents the name of the java field that corresponds to the injected TableColumn(name), it is a string column.

    @Key                                                //Identifying primary key
    @Field
    private Long id;

    @Field                                              //Each field is an private attribute of the Group class.
    private String name;
	
	
	public Group(Long id, String name)                  //Object Constructor
    {
        this.id = id;
        this.name = name;
    }
    
    public Long getId()
    {
        return id;
    }

    public void setId(Long id)                         //set and get methods for every field or attribute
    {
        this.id = id;
    }

    public String getName()
    {
        return name;
    }

    public void setName(String name)
    {
        this.name = name;
    }
    
   
}
```

Let's see User entity.
 

```java
@Entity(table = "users")          //entity for users table. 
public class User
{
    @DbObject
    public static Table<User> TABLE;                      //Identifying the type of the entity that the table is mapped to (User).

    @DbObject("id")
    public static TableNumberColumn<User, Long> ID;

    @DbObject("name")
    public static TableStringColumn<User> NAME;

    @DbObject("clasif")
    public static TableColumn<User, Character> CLASIF;
    
    @DbObject("enable")
    public static TableColumn<User, Boolean> ENABLED;

    @DbObject("counts")
    public static TableNumberColumn<User, Byte> COUNTS;
    
    @DbObject("age")
    public static TableNumberColumn<User, Short> AGE;

    @DbObject("mins")
    public static TableNumberColumn<User, Integer> MINS;

    @DbObject("year")
    public static TableNumberColumn<User, Long> YEAR;

    @DbObject("credit")
    public static TableNumberColumn<User, Float> CREDIT;

    @DbObject("money")
    public static TableNumberColumn<User, Double> MONEY;

    @DbObject("birthday")
    public static TableColumn<User, Date> BIRTHDAY;

    @DbObject("updated")
    public static TableColumn<User, java.sql.Date> UPDATED;

    @DbObject("created")
    public static TableColumn<User, Timestamp> CREATED;

    @DbObject("hour")
    public static TableColumn<User, Time> HOUR;
    
    @DbObject("group")                                       //Identifying the field that represents the relation with the User entity.
    public static TableRelationColumn<User, Group> GROUP;     
	
    @Key
    @Field
    private Long id;

    @Field
    private String name;
    
    @Field
    private Character clasif;
    
    @Field
    private Boolean enable;
    
    @Field
    private Byte counts;
    
    @Field
    private Short age;
    
    @Field
    private Integer mins;
    
    @Field
    private Long year;
    
    @Field
    private Float credit;
    
    @Field
    private Double money;
    
    @Field
    private Date birthday;
    
    @Field
    private java.sql.Date updated;
    
    @Field
    private Timestamp created;

    @Field
    private Time hour;
    
    @Field(column = "id_group")      //The relation is with the entity Group, the foreign key is **id_group**.
    private Group group;             
    
	/*
	 *Constructor
 	 *set and get methods for every field or attribute
	*/
    
}
```



# EntityContext and CRUD Operations

In order to create, read, update and delete entitys you must have access to an EntityContext, An EntityContext can be created like this using the JDBCService from Bridje JDBC.

´´´java
    JdbcService jdbc = Ioc.context().find(JdbcService.class);                  //Get the JdbcService instance.
    DataSourceConfig config = new DataSourceConfig();                          //Create a new DataSource configuration object.
    config.setDriver("org.h2.Driver");                                         //Set the JDBC driver for the connection (ex: com.mysql.jdbc.Driver for MySQL server).
    config.setUrl("jdbc:h2:./target/h2testdb");                                //Set the JDBC url connection string (ex: jdbc:mysql://localhost:3306/database).
    config.setUser("sa");                                                      //Set a valid database user with the required privileges on the target database.
    config.setPassword("");                                                    //Set the password.
    DataSource ds = jdbc.createDataSource(config);                             //Create the DataSource, and now we can use the DataSource.
    EntityContext ctx = Ioc.context().find(OrmService.class).createContext(ds);//Access to EntityContext.
´´´

You can call the fixTable method to create the necesary tables into the database before you can do any CRUD operation.

´´´java
        ctx.fixTable(Group.TABLE);
        ctx.fixTable(User.TABLE);
´´´

This code will create the specified table if it does not exists, if the table alrready exists in the database the framework will attempt to create any column or index that is missing.

#Inserting and updating an entity.

In order to insert an entity you must call the insert method:

```java
        Group group = new Group(2, "admin");
        ctx.insert(group);
```

Updating an entity:

```java
        Group group = ctx.find(Group.TABLE, 2);
        group.setName("especial admins");
        ctx.update(group);                      //or ctx.update(group, group.getId()); 
        
```

#Deleting an entity.

```java
        Group group = ctx.find(Group.TABLE, 2);
        ctx.delete(group);
        
```

#Inserting relations.

```java
    User user = new User();
    user.setId(Long.MIN_VALUE);
    user.setName("admin");                   //We can save the rest of the attributes if we desired.
	
	/*
	*  Others set methods (for example: user.setBirthday(new Date(1983, 12, 4)), user.setEnable(1), .......)
	*/
  
    Group group = ctx.find(Group.TABLE, 2);
    user.setGroup(group);                   //saving relation. 
    ctx.insert(user);                       //Creating the firt user.
        
```



# Querys

You can perform querys like this:
```java
ctx.query(User_.table)
                .orderBy(User_.age.asc())
                .join(User_.group)
                .where(Group_.name.eq("Admins 2").or(User_.name.like("%Admin%")))
                .orderBy(Group_.name.asc())
                .fetchOne()
```

In this example the User_ class will be generated at compile time by an annotation processor that the framework provides, with this class you can create conditions, order by statements, and joins, to use in your querys.


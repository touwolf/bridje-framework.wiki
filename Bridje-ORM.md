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
## Entitys

**Bridje ORM** use entitys as the mapping concepts of database tables in your code. Entitys has fields that can be mapped to
table columns, and relations for mapping foreign keys. An entity looks like this:

```java
@Entity(table = "users")
public class User
{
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
    private Date brithday;
    
    @Field
    private java.sql.Date updated;
    
    @Field
    private Timestamp created;

    @Field
    private Time hour;
    
    @Relation(column = "id_group")
    private Group group;

    ......
}
```

# EntityContext and CRUD Operations

In order to create, read, update and delete entitys you must have access to an EntityContext, An EntityContext can be created like this using the JDBCService from Bridje JDBC.

´´´java
        JdbcService jdbc = Ioc.context().find(JdbcService.class);
        DataSourceConfig config = new DataSourceConfig();
        config.setDriver("org.h2.Driver");
        config.setUrl("jdbc:h2:./target/h2testdb");
        config.setUser("sa");
        config.setName("H2TestDB");
        config.setPassword("");
        DataSource ds = jdbc.createDataSource(config);
        ctx = Ioc.context().find(OrmService.class).createContext(ds);
´´´

You can call the fixTable method to create the necesary tables into the database before you can do any CRUD operation.

´´´java
        ctx.fixTable(User.class);
        ctx.fixTable(Group.class);
´´´

This code will create the specified table if it does not exists, if the table alrready exists in the database the framework will attempt to create any column or index that is missing.

In order to insert an entity you must call the insert method.
```java
        Group group = new Group(1l, "Admins");
        ctx.insert(group);
```

The select update and delete methods are similars.
```java
        User user = ctx.findOne(User.class, 1l);
        .....
        ctx.update(user);
        //or
        ctx.update(user, user.getId());
        .....
        ctx.delete(user);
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


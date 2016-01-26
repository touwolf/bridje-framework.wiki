# Introduction

Bridje XSD Maven Plugin allows you to create an xsd (xml schema) file from JAXB annotated classes. To use it all you need to do is configure your pom.xml like this.
```xml
    <build>
        <plugins>
			...
            <plugin>
                <groupId>org.bridje</groupId>
                <artifactId>bridje-xsd-maven-plugin</artifactId>
                <version>0.1.2</version>
                <executions>
                    <execution>
                        <id>generate-mymodel-xsd</id>
                        <goals>
                            <goal>generate-xsd</goal>
                        </goals>
                        <configuration>
                            <classes>
                                <class>somepackage.MyXmlRootElementClass</class>
                            </classes>
                            <modelName>xsdFileName</modelName>
                        </configuration>
                        <phase>compile</phase>
                    </execution>
                </executions>
            </plugin>
			...
        </plugins>
    </build>
```

# Configuration and Usage

## Goals

The plugin offers only one goal, the **generate-xsd** goal. This goal must be proccessed after the target classes has been compiled. The goal will produce an xsd file from the JAXB classes you especify in the **classes** section. The file will be put in the target directory with the name you especify in the **modelName** parameter.

```xml
    <configuration>
        <classes>
            <class>somepackage.MyXmlRootElementClass</class>
        </classes>
        <modelName>xsdFileName</modelName>
    </configuration>
```

In this example **somepackage.MyXmlRootElementClass** is assumed to be on the project class path an the result xsd will be put in the **target/xsdFileName.xsd** file.

## Important

This plugin work upon JAXB classes so any class especified in the **classes** section must be a XmlRootElement class, like this.

```xml
package somepackage;

import javax.xml.bind.annotation.XmlRootElement;

@XmlRootElement
public class MyXmlRootElementClass
{
    ....
}
```

Check for [JAXB Documentation](https://jaxb.java.net/tutorial/) if you have more questions on it´s use.
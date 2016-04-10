# Introduction

Bridje JavaFX is a docking framework for JavaFx, it can be used with maven from central repository.

```xml
    <dependencies>
        ....
        <dependency>
            <groupId>org.bridje</groupId>
            <artifactId>bridje-jfx</artifactId>
            <version>0.1.7</version>
        </dependency>
        ....
    </dependencies>
```

# Workspaces and WorkspacePanels

The workspace and workspace panel concepts are tight together, the first represent the an spece in wicht the second can be dock on. Both concepts are mean to be use by extending Bridje IoC components like this.

```java
@Component
public class MainPanel extends Workspace
{
    
}

@Component
@LoadFXML
@DockOn(position = Position.CENTER, subPosition = Position.CENTER)
public class TeachersManager extends WorkspacePanel
{

}
```

In the previous example the MainPanel class is the workspace and the TeachersManager is a Workspace panel that will be docked on the center area of the workspace.



# Simple multimodule decouple GUI with javafx

Create a parent project and 3 child modules with this names

dockui-parent: The parent pom project
 - dockui-core Module for the basics classes and services
 - dockui-main The running project
 - dockui-projects A module for project information
 
Lets start implementing the dockui-core module, Create a ContentWindow class for panes that will be located in the editor area.

```java
import javafx.scene.layout.BorderPane;

public class ContentWindow extends BorderPane
{
    private String title;

    public String getTitle()
    {
        return title;
    }

    public void setTitle(String title)
    {
        this.title = title;
    }
}
```

Create an enumerator that will define the position of the ToolWindows

```java
public enum ToolWindowPosition
{
    LEFT,
    RIGHT,
    BOTTOM;
}
```

Create a ToolWindow class for panes that will be located in the borders of the editor area.

```java
public abstract class ToolWindow extends BorderPane
{
    private final ToolWindowPosition position;

    private final String title;

    public ToolWindow(ToolWindowPosition position, String title)
    {
        this.position = position;
        this.title = title;
    }

    public ToolWindowPosition getPosition()
    {
        return position;
    }

    public String getTitle()
    {
        return title;
    }
}
```

Now lets create a service interface to expouse the funtionality of the main frame for the app.

```java
public interface DockUIService
{
    void start(Stage stage);
    
    void addContent(ContentWindow content);
}
```

And now we can implement this class in a private component, that will be the main frame of the app.

```java
@Component
class DockUIServiceImpl extends BorderPane implements DockUIService
{
    @Inject
    private List<ToolWindow> tools;
    
    @Inject
    private List<Button> toolBarButtons;
    
    private TabPane leftTabs;

    private TabPane rightTabs;

    private TabPane bottomTabs;
    
    private TabPane contentTabs;

    private ToolBar toolBar;

    @Override
    public void start(Stage stage)
    {
        initToolBar();
        initTools();
        Scene scene = new Scene(this);
        stage.setTitle("Dock UI - Tutorial");
        stage.setScene(scene);
        stage.setWidth(1024);
        stage.setHeight(768);
        stage.show();
    }

    private void initTools()
    {
        leftTabs = new TabPane();
        rightTabs = new TabPane();
        bottomTabs = new TabPane();
        contentTabs = new TabPane();
        SplitPane spHor = new SplitPane(leftTabs, contentTabs, rightTabs);
        spHor.setOrientation(Orientation.HORIZONTAL);
        spHor.setDividerPositions(0.1, 0.9);
        SplitPane spVer = new SplitPane(spHor, bottomTabs);
        spVer.setOrientation(Orientation.VERTICAL);
        spVer.setDividerPositions(0.9);
        setCenter(spVer);

        for (ToolWindow tool : tools)
        {
            switch(tool.getPosition())
            {
                case LEFT:
                    leftTabs.getTabs().add(new Tab(tool.getTitle(), tool));
                    break;
                case RIGHT:
                    rightTabs.getTabs().add(new Tab(tool.getTitle(), tool));
                    break;
                case BOTTOM:
                    bottomTabs.getTabs().add(new Tab(tool.getTitle(), tool));
                    break;
            }
        }
    }

    @Override
    public void addContent(ContentWindow content)
    {
        contentTabs.getTabs().add(new Tab(content.getTitle(), content));
    }

    private void initToolBar()
    {
        toolBar = new ToolBar();
        toolBar.getItems().addAll(toolBarButtons);
        setTop(toolBar);
    }
}
```

This implementation will allow us to create components that extends from Button and ToolWindow and they will be injecte into the right place in the main pane. Now we are goin to implement the dockui-projects module to create a tool window for the projects.

Lets start by implementing an scope class for bridje ioc, in the dockui-projects module.

```java
public class Project implements Scope
{
    private String name;

    private IocContext<Project> context;

    public Project(String name)
    {
        this.name = name;
    }

    public IocContext<Project> getContext()
    {
        return context;
    }

    void setContext(IocContext<Project> context)
    {
        this.context = context;
    }
    
    public String getName()
    {
        return name;
    }

    public void setName(String name)
    {
        this.name = name;
    }
    
    @Override
    public void preCreateComponent(Class<Object> clazz)
    {
    }

    @Override
    public void preInitComponent(Class<Object> clazz, Object instance)
    {
    }

    @Override
    public void postInitComponent(Class<Object> clazz, Object instance)
    {
    }

    @Override
    public String toString()
    {
        return name;
    }
}
```

This class will serve as scope identifier, we will use it later for the projects scope.

Now we implement the ProjectsWindow.

```java
@Component
class ProjectsWindow extends ToolWindow
{
    private TreeView treeView = new TreeView<>();

    public ProjectsWindow()
    {
        super(ToolWindowPosition.LEFT, "Projects");
        setCenter(treeView);
        treeView.setRoot(new TreeItem<>("Projects"));
        treeView.setShowRoot(false);
    }
}
```

This component will be on the left side of the workspace. and will have the name "Projects" as you can see we use the parent constructor like this **super(ToolWindowPosition.LEFT, "Projects");**

Lets jump now to the dockui-main to create the main class and run the application for the first time.

Create a javafx application like this in the dockui-main module.

```java
public class App extends Application
{
    public static void main(String[] args)
    {
        Application.launch(App.class, args);
    }

    @Override
    public void start(Stage stage) throws Exception
    {
        DockUIService dockUi = Ioc.context().find(DockUIService.class);
        dockUi.start(stage);
    }
}
```

Now compile all 3 modules and run the docui-main. You should see our **Projects** window on the left side of the workspace.

Now lets get back to the dockui-projects module to create some new funtionality.

We will define now the ProjectTreeItem class for the nodes in the project tree.

```java
@Component(scope = Project.class)
class ProjectTreeItem extends TreeItem<Project>
{
    @Inject
    private Project project;
    
    @Inject
    private DockUIService serv;

    @PostConstruct
    public void init()
    {
        setValue(project);
    }
}
```

You can see that this component it´s not in the Application scope, rather it is in the Projects scope. this mean that to access this component we will have to create a new child scope with the IocContext interface. This will help us to create new projects when ever we whant and still have the funcionality of the Ioc for the projects.

Lets now create an editor window for the projects.

```java

@Component(scope = Project.class)
class ProjectEditorWindow extends ContentWindow
{
    @Inject
    private Project project;

    @PostConstruct
    public void init()
    {
        setTitle(project.getName());
    }
}
```

This component is also located in the Project scope. so we can use it with the ProjectTreeItem.

Now create a new method open in the ProjectTreeItem that will allow us to add the editor to the center of the workspace every time the user whats to open a project. Modify the ProjectTreeItem class to looks like this.

```java
@Component(scope = Project.class)
class ProjectTreeItem extends TreeItem<Project>
{
    @Inject
    private Project project;
    
    @Inject
    private DockUIService serv;
    
    @Inject
    private ProjectEditorWindow editor;
    
    @PostConstruct
    public void init()
    {
        setValue(project);
    }

    public void open()
    {
        serv.addContent(editor);
    }
}
```

And now modify the ProjectsWindow to add the context menu for a project.

```java

@Component
class ProjectsWindow extends ToolWindow
{
    private TreeView treeView = new TreeView<>();

    public ProjectsWindow()
    {
        super(ToolWindowPosition.LEFT, "Projects");
        setCenter(treeView);
        treeView.setRoot(new TreeItem<>("Projects"));
        treeView.setShowRoot(false);
        ContextMenu ctxMenu = new ContextMenu();
        ctxMenu.getItems().add(new MenuItem("Open")
        {
            {
                setOnAction((event) ->{
                    if(treeView.getSelectionModel().getSelectedItem() != null 
                            && treeView.getSelectionModel().getSelectedItem() instanceof ProjectTreeItem)
                    {
                        ((ProjectTreeItem)treeView.getSelectionModel().getSelectedItem()).open();
                    }
                });
            }
        });
        treeView.setContextMenu(ctxMenu);
    }
    
    public void addProject(String projectName)
    {
        IocContext<Project> projectCtx = Ioc.context().createChild(new Project(projectName));
        ProjectTreeItem treeItem = projectCtx.find(ProjectTreeItem.class);
        treeView.getRoot().getChildren().add(treeItem);
    }
}
```

Notice that we also add the **addProject** method that allow us to create a new project, you can see that every time we whant to add a project we need to create a child context like this **Ioc.context().createChild(new Project(projectName));** This statement will create a new IocContext for the Project scope, and with it we can have all the components in that scope available to us so we can find the **ProjectTreeItem** component in that scope. Finally we add the item to the root of the tree view.

Now lets create an action that will allow us to crete new projects. Create a new component for this.

```java
@Component
class NewProject extends Button
{
    @Inject
    private DockUIService serv;
    
    @Inject
    private ProjectsWindow projectWind;

    public NewProject()
    {
        setText("New");
        setOnAction((ActionEvent t) ->
        {
            projectWind.addProject("New Project");
        });
    }
}
```

This action extends from button so the it will be injected in the workspace tool bar.

And this is it, comple all the projects and run you shold now be able to add new projects and by right click on a project the project editor window should pop up in the center of the workspace.


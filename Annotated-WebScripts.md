Basic webscript sample
----------------------

```java
@Component
@WebScript
@Authentication(AuthenticationType.USER)
public class NodeScript {
    @Autowired NodeService nodeService;

    @Uri(value = "/nodename")
    public Object index(@RequestParam NodeRef node, WebScriptResponse response) {
        Serializable name = nodeService.getProperty(node, ContentModel.PROP_NAME);
        response.getWriter().append(name);
    }
}
```

* `@Component` registers our webscript as a Spring bean. This is the basic requirement for any webscript.
* `@WebScript` tags this instance as a webscript and allows you to set a description and family. (similar to the .desc.xml)
* `@Uri` defines individual webscript endpoints which by default are set to accept http GET calls.
* `@RequestParam` allows you bind http parameters (?noderef=workspace...) to uri method parameters. The parameter name is by default deduced via reflection (debug compile required). Supported data conversions are:
    * String
    * String[]
    * Long
    * Long[]
    * Integer
    * Integer[]
    * Boolean
    * Boolean[]
    * QName
    * NodeRef

If you need either the WebScriptRequest or WebScriptResponse, simply add a parameter with the matching type. (like the response in the example)

UriVariable
-----------

Similar to the `@RequestParam`, but binds a parameter to a url variable, not a parameter.

Used as `GET /alfresco/service/hello/you`.

```java
@Uri(“/hello/{name}”)
public void sayHello(@UriVariable String name, WebScriptResponse response) {
    response.getWriter().append(name);
}
```

Attribute providers and injection
---------------------------------

Attribute providers are based on Spring MVC. It allows you to register your own dependency providers for method parameters.
If you often need a state-full object inside your uri handling methods, you can create an Attribute prodiver method for it.
These provider methods can in turn receive dependencies via their method parameters.

This example shows how you can define a reusable JSONOutput provider for all controller classes that extend an abstract class.

Other examples might be request or response helper classes that offer convenience methods on top of the request or response.

The `@Attribute` annotation is used in 2 ways:
* mark a method parameter that should be provided by an Attribute provider (receiver)
* mark a method that is capable of providing parameters (provider)

```java
public abstract class MyAbstractController {
    @Attribute
    protected JSONOutput jsonOutput(final WebScriptResponse response) throws IOException {
        return new JSONOutput(response);
    }

    protected class JSONOutput {
        private final WebScriptResponse response;

        public JSONOutput(WebScriptResponse response) {
            this.response = response;
        }

        public JSONWriter getWriter() throws IOException {
            response.setContentType("application/json");
            response.setContentEncoding("utf-8");
            response.setHeader("Cache-Control", "no-cache");
            return new JSONWriter(response.getWriter());
        }
    }
}
```

```java
public class TimeController extends MyAbstractController {
    @Uri(“/time”)
    public void sayHello(@Attribute JSONOutput jsonOutput) {
        JSONWriter json = jsonOutput.getWriter();
        json.object()
                .key("time").value(System.currentTimeMillis())
            .endObject();
    }
}
```

Multipart
---------

There are 2 ways to handle uploads:

Using `Content`
```java
@Uri(“/upload”)
public void uploadContent(Content content, @Header(“Content-Type”) String cType) {
	content.getInputStream();
}
```

or a regular `File`

```java
@Uri(“/upload”)
public void uploadContent(File file) {
	file.isFile();
}
```

Templates
---------

By returning a `Map` from your controller, the framework knows to look for a matching template.

```java
@Component @WebScript
public class Sample {
    @Uri(“/hello/{name}”)
    public Map<String,Object> sayHello(@UriVariable String name) {
        Map<String,Object> model = new HashMap<String,Object>();
        
        model.put("name", name);
        
        return model;
    }
}
```

The template is expected to reside in the same package and the name is constructed as follows:
`<class>.<method>.<httpmethod>.<format>.ftl` -> `Sample.sayHello.get.html.ftl`

If you do not provide a template with the correct name, the expected path + name will be printed in the output.

You can also define an explicit template path using `@ResponseTemplate`. With this annotation set on the method, a template will be used despite the return type. (Map no longer required)

As a final note, you can also inject the model:

```java
public void sayHello(@Model Map<String,Object> model) {
    model.put("name", name);
}
```

This can be very useful in combination with `@Before` handlers. (provide default model data)

Error templates
---------------

When (not if) errors occur, you might want to have a special template in place to render the error or a useful error message for the user.

You can do this at several granularities:
* `<classname>.<method>.html.404.ftl`
* `<package>.html.404.ftl`
* `html.404.ftl`

Exception handlers
------------------

If you want to reuse logic to handle exceptions across WebScript methods or classes, consider annotating a dedicated method with `@ExceptionHandler`:

```java
@ExceptionHandler(IllegalArgumentException.class)
protected void handleIllegalArgument(IllegalArgumentException exception, WebScriptResponse response) {
    response.setStatus(400);
}
```

Before
------

Any generic initialization can be put in WebScript initialization method, marked with `@Before`. (inherited from superclasses)

Serving static resources
------------------------

For now, have a look at the `nl.runnable.alfresco.controlpanel.Resources` (control-panel module) class for an example of how to serve your .js,.css files from a dynamic extension.

The `AbstractBundleResourceHandler` will be moved to a separate module in the future. You can import the control-panel bundle or simply copy-paste until then.
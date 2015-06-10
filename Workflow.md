Workflow definitions
--------------------

Similar to the support for dynamic document models, workflow definition files can be packaged in your extension jar.

They should be placed under `/META-INF/alfresco/workflows/*.bpmn20.xml`.

The framework will put all found definition files in Alfresco's `Data Dictionary / Workflow Definitions` folder if their content does not match any existing file with the same name.

The actual registration of the workflow is handled by an Alfresco policy.

This means that unlike the standard workflow deployer bean, your workflow version will not get incremented on every restart of Alfresco.

Service tasks
-------------

Activiti allows you to reference Java classes to handle automated workflow steps. However, referencing existing Spring beans is not an option.

So Dynamic extensions contains a specific Delegate class that allows you to reference a Dynamic Extension component.

In your bpmn20.xml, define a service class:

```xml
<serviceTask id="myCustomService" name="DoSomethingDynamic" activiti:class="com.github.dynamicextensionsalfresco.workflow.activiti.DelegateTask">
  <extensionElements>
    <activiti:field name="componentId">
      <activiti:string><![CDATA[myextension.someComponent]]></activiti:string>
    </activiti:field>
  </extensionElements>
</serviceTask>
```

The important elements are the `activiti:class` and the `componentId` activiti field.
The DelegateTask will look for a Spring component with a bean id matching the componentId and implementing the activiti `JavaDelegate` interface.

Note that activiti has no knowlegde of dynamic extensions, so there is no scoping when it comes to looking for a matching component.
This means that you should take care of using a unique componentId. You can do this with the component annotation: `@Component("myextension.doSomething")`.

Here is the complete example:

```java
@Component("myextension.someComponent")
public class DoSomething implements JavaDelegate {
  public void execute(DelegateExecution execution) {}
}
```

Task listeners
--------------

Task listeners can be used to add behaviour to the start or end of a workflow (user)task.

The concept is very similar, in the extensionelements of a task:

```xml
<activiti:taskListener event="complete" class="com.github.dynamicextensionsalfresco.workflow.activiti.DelegateTaskListener">
    <activiti:field name="componentId">
        <activiti:string><![CDATA[myextension.someComponent]]></activiti:string>
    </activiti:field>
</activiti:taskListener>
```

```java
@Component("myextension.someComponent")
public class DoSomething implements TaskListener {
  public void notify(DelegateTask delegateTask) {}
}
```

Execution listener
------------------

And finally, listeners to be used for the execution level (workflow process):

```xml
<activiti:executionListener class="com.github.dynamicextensionsalfresco.workflow.activiti.DelegateExecutionListener" event="end">
    <activiti:field name="componentId">
        <activiti:string><![CDATA[myextension.someComponent]]></activiti:string>
    </activiti:field>
</activiti:executionListener>
```

```java
@Component("myextension.someComponent")
public class DoSomething implements ExecutionListener {
  public void notify(DelegateExecution delegateTask) {}
}
```

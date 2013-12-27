## Development
Dynamic Extensions provides a convenient way of registering custom content models with the Alfresco Data Dictionary. (See the <a href="http://wiki.alfresco.com/wiki/Data_Dictionary_Guide">Data Dictionary Guide</a> for more info on content models.)

To have XML content models registered automatically, place them in this location in your extension:

<code>/META-INF/alfresco/models</code> <a href="https://github.com/lfridael/dynamic-extensions-for-alfresco/tree/master/example-dynamic-extension/src/main/resources/META-INF/alfresco/models">See example project</a>

When Dynamic Extensions installs an extension it scans for the presence of XML files in this folder and registers the content models with the Data Dictionary. It subsequently unregisters the content models from the Data Dictionary when it uninstalls an extension.

Dynamic Extensions assumes the XML files in this folder contain content models, any other XML content will yield an error. It ignores everything in this folder that is not an XML file.

### Reference

* <a href="http://wiki.alfresco.com/wiki/Data_Dictionary_Guide">Data Dictionary Guide</a> (Alfresco Wiki)

## Production
While the standard behavior described above is very convenient during development, it is not suitable for production environments. Alfresco's indexing processes expect models to be present at all times and this is not the case for dynamic extensions that are installed/uninstalled.

Therefore, an alternative model registrar can be activated by overriding the standard modelRegistrar:
```java
@Component("modelRegistrar")
public class ModelRegister extends RepositoryModelRegistrar implements InitializingBean {
    @Override
    public void afterPropertiesSet() throws Exception {
        registerModels();
    }
}
```
Simply create the above bean in your extension.
This implementation will register your model xml files in the Data Dictionary. This means they will always be present for any indexing processes.
The downside is that you cannot make breaking changes to your model if it impacts repository data.
(same behaviour as manual upload to Data Dictionary / Models)
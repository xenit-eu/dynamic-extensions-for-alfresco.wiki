Dynamic Extensions provides a convenient way of registering custom content models with the Alfresco Data Dictionary. (See the <a href="http://wiki.alfresco.com/wiki/Data_Dictionary_Guide">Data Dictionary Guide</a> for more info on content models.)

To have XML content models registered automatically, place them in this location in your extension:

<code>/META-INF/alfresco/models</code> <a href="https://github.com/lfridael/dynamic-extensions-for-alfresco/tree/master/example-dynamic-extension/src/main/resources/META-INF/alfresco/models">See example project</a>

When Dynamic Extensions installs an extension it scans for the presence of XML files in this folder and registers the content models with the Data Dictionary. It subsequently unregisters the content models from the Data Dictionary when it uninstalls an extension.

Dynamic Extensions assumes the XML files in this folder contain content models, any other XML content will yield an error. It ignores everything in this folder that is not an XML file.

# Reference

* <a href="http://wiki.alfresco.com/wiki/Data_Dictionary_Guide">Data Dictionary Guide</a> (Alfresco Wiki)
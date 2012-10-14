Dynamic Extensions provides a convenient way of registering custom content models with the Alfresco Data Dictionary.

To have XML content models registered automatically, place them in this location:

<code>/META-INF/alfresco/models</code>

<a href="https://github.com/lfridael/dynamic-extensions-for-alfresco/tree/master/example-dynamic-extension/src/main/resources/META-INF/alfresco/models">See example project</a>

Dynamic Extensions scans extensions for XML files in this folder  and registers the content models with the Data Dictionary. The content models are unregistered from the Data Dictionary when the extension is uninstalled.

Make sure the XML files in this folder contain content models; putting any other XML content in this location will yield an error. Everything that is not an XML file is ignored.

# Reference

* <a href="http://wiki.alfresco.com/wiki/Data_Dictionary_Guide">Data Dictionary Guide</a> (Alfresco Wiki)
# Models

Dynamic Extensions provides a convenient way of registering custom content models with the Alfresco Data Dictionary. (See the <a href="http://wiki.alfresco.com/wiki/Data_Dictionary_Guide">Data Dictionary Guide</a> for more info on content models.)

To have XML content models registered automatically, place them in this location in your extension:

<code>/META-INF/alfresco/models</code> <a href="https://github.com/laurentvdl/example-dynamic-extension/tree/master/src/main/resources/META-INF/alfresco/models">See example project</a>

When Dynamic Extensions installs an extension it scans for the presence of XML files in this folder and registers/updates the content models with the Data Dictionary. Uninstalling an extension does not remove the model as this would cause the model to disappear during restarts.

Dynamic Extensions assumes the XML files in this folder contain content models, any other XML content will yield an error. It ignores everything in this folder that is not an XML file.

### Reference

* <a href="http://wiki.alfresco.com/wiki/Data_Dictionary_Guide">Data Dictionary Guide</a> (Alfresco Wiki)

Note that you cannot make breaking changes to your model. Alfresco will refuse to update the model in this case.
(same behaviour as manual upload to Data Dictionary / Models)

# Translations

As of DE 1.3, you can provision your model translation files (.properties) in the `/META-INF/alfresco/messages` path of your extension jar.

Any property files in this path will be stored in the `Data Dictionary / Messages` repository folder and registered with the Alfresco `MessageService`.

_this feature remains unpredictable due to the indexing latency of Alfresco: https://github.com/laurentvdl/dynamic-extensions-for-alfresco/issues/116_
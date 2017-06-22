Dynamic extensions will run just fine with the default settings, but you may want to disable hot deployment
in a production environment or adjust the temporary folder.

These settings can be overriden by placing the osgi-container.properties [osgi-container.properties](https://github.com/xenit-eu/dynamic-extensions-for-alfresco/blob/master/alfresco-dynamic-extensions-repo/configuration/osgi-container.properties) in the classpath (tomcat/shared/classes) at `dynamic-extensions/osgi-container.properties` and uncommenting the required properties.

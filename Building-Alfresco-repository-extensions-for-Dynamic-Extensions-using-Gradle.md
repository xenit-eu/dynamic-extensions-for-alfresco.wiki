This page explains how to build Alfresco repository extensions for Dynamic Extensions using the <a href="http://www.gradle.org/">Gradle build system</a>.

> <a href="http://www.gradle.org/get-started">Get started</a> with Gradle if you're not familiar with it yet.

## Alfresco Dynamic Extension Gradle plugin

As of milestone 5, Dynamic Extensions has a convenient Gradle plugin for managing projects that create Java-based Alfresco repository extensions.

The Gradle plugin offers the following features:

* Add compile dependencies, such as the Alfresco API and Dynamic Extensions libraries.
* Configure OSGi settings to resolve potential classloading problems when generating CGLIB proxies. (Spring uses CGLIB under the hood to implement AOP and `@Configuration`, for example.)
* Hot-deploy extensions to Dynamic Extensions-enabled Alfresco repositories during the build cycle.

> Repository extensions must be packaged as OSGi bundles. Essentially, OSGi bundles are regular JARs with some OSGI-specific metadata in their manifest. Direct OSGi usage can be tricky, but the Gradle plugin (along with Dynamic Extensions itself) takes care of the OSGi specifics automatically.

## Configuring Gradle to use the Alfresco Dynamic Extension plugin

> This tutorial contains step-by-step instructions for creating a Gradle build file. You can always refer to the <a href="https://github.com/lfridael/example-dynamic-extension">example-dynamic-extension</a> project for a complete, working example. 

Add the code below to `build.gradle` in your project's directory.

```groovy
buildscript {
  repositories {
    maven {
      url 'https://raw.github.com/lfridael/dynamic-extensions-for-alfresco/mvn-repo/'
    }
  }
  dependencies {
    classpath group: 'nl.runnable.alfresco.dynamicextensions', name: 'gradle-plugin', version: '1.0.0.M5-SNAPSHOT'
  }
}
```

This ensures makes the Alfresco Dynamic Extension plugin is available to the Gradle build. You may have noticed that plugin the points to a SNAPSHOT dependency. There is no proper release yet, as the plugin is currently under development.

Next, apply the plugin to your project:

```groovy
apply plugin: 'alfresco-dynamic-extension'
```

## Project directory layout

The Alfresco Dynamic Extension plugin configures the project to use the <a href="http://www.gradle.org/docs/current/userguide/java_plugin.html">Java plugin</a> automatically.

By default the Java plugin uses the Maven directory layout:

* `src/main/java`
* `src/main/resources`
* `src/test/java`
* `src/test/resources`

You can reconfigure the directory layout any way you want, however.

### Example extension code

There aren't many Dynamic Extension examples yet, more will be coming soon. Look into these projects for code examples:

* <a href="https://github.com/lfridael/example-dynamic-extension">Example Dynamic Extension</a>
* <a href="https://github.com/lfridael/vault/tree/master/vault-api">Vault API</a> (still a Maven project)
* <a href="https://github.com/lfridael/dynamic-extensions-for-alfresco/tree/master/control-panel">Dynamic Extensions control panel</a> (also a Maven project)

## Build the project

To build the project:

```bash
gradle clean build
```

Use the <a href="http://www.gradle.org/docs/current/userguide/gradle_daemon.html">Gradle daemon</a> for faster builds:

```bash
gradle clean build --daemon
```

The bundle JAR is built in `build/libs`. You can now install this JAR in Dynamic Extensions to deploy the code right away.

## Installling the extension

### Installing the extension through the Control Panel

Dynamic Extensions offers a Control Panel interface for managing extensions.

Assuming a standard Community installation, you can access the Control Panel here:
<a href="http://localhost:8080/alfresco/service/dynamic-extensions/">`http://localhost:8080/alfresco/service/dynamic-extensions/`</a>

<img src="dynamic-extensions-control-panel.png" alt="Dynamic Extensions Control Panel" width="986" height="914"></img>

You can install the bundle either by:

* Uploading the bundle through the Control Panel interface.
* Manually copying the bundle to the bundle installation directory.

### Installing the extension through the Gradle plugin

The Gradle plugin adds an `installBundle` task for installing the extension bundle during a build cycle.

> The `installBundle` task depends on the standard `build` task from the Java plugin. In other words: you can use `installBundle` in place of `build`.

Add this to `build.gradle`:

```groovy
installBundle {
  // Installing to the repository requires an admin account.
  toRepository(username: username, password: password)
  // By default, the plugin uses this service endpoint: http://localhost:8080/alfresco/service/
  // You can reconfigure the endpoint as follows.
  // toRepository(host: 'my.alfresco.host', port: '80', servicePath: '/path/to/alfresco/service/)
}
```

This approach uses the REST API, hence the need for authentication.

Then invoke the `installBundle` task (instead of `build`) and pass the username and password through the `-P` command-line options:

```bash
gradle clean installBundle -Pusername=... -Ppassword=...
```

Using command-line options is just one way of providing the username/password to the project. (You can, for instance, use a `.properties` file if you prefer. Gradle projects are Groovy code after all.)

### Alternative: have the Gradle plugin install the extension through to the filesystem

> It's not recommended to deploy a bundle through both the REST API and the filesystem at the same time. One will overwrite another, as OSGI does not allow installing duplicate bundles.

```groovy
installBundle {
  // Note: the Control Panel shows the location of the bundle install directory.
  toDirectory('/path/to/bundle/install/directory')
}
```

## Fine-tuning bundle settings

Fine-tuning bundle settings is optional, but recommended:

```groovy
version = '1.0.SNAPSHOT'
// The plugin adds a 'bundle' object for configuring OSGi bundle settings:
bundle.name = 'My extension'
bundle.description = 'A more elaborate description...'
```

## Future improvements

* Create a standalone AMP file use in production. The idea behind using an AMP is to line up the use of Dynamic Extensions with standard Alfresco application management practices.
* Support for writing extensions in Groovy. (The Groovy runtime is actually an OSGi bundle.)
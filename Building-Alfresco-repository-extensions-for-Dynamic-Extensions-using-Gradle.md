This page explains how to build Alfresco repository extensions for Dynamic Extensions using the <a href="http://www.gradle.org/">Gradle build system</a>.

> <a href="http://www.gradle.org/get-started">Get started</a> with Gradle if you're not familiar with it yet.

## Alfresco Dynamic Extension Gradle plugin

As of milestone 5, Dynamic Extensions has a convenient Gradle plugin for managing projects that create Java-based Alfresco repository extensions.

The Gradle plugin offers the following features:

* Add compile dependencies, such as the Alfresco API and Dynamic Extensions libraries.
* Configure OSGi settings to resolve potential classloading problems when generating CGLIB proxies. (Spring uses CGLIB under the hood to implement AOP and `@Configuration`, for example.)
* Hot-deploy extensions to Dynamic Extensions-enabled Alfresco repositories during the build cycle.

> Repository extensions must be packaged as OSGi bundles. Essentially, OSGi bundles are regular JARs with some OSGI-specific metadata in their manifest. Direct OSGi usage can be tricky, but the Gradle plugin (along with Dynamic Extensions itself) takes care of the OSGi specifics automatically.

## Configuring the Gradle plugin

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

## Project layout

The Alfresco Dynamic Extension plugin configures the project to use the <a href="http://www.gradle.org/docs/current/userguide/java_plugin.html">Java plugin</a> automatically.

By default the Java plugin uses the Maven standard directory layout for Java projects:

* `src/main/java`
* `src/main/resources`
* `src/test/java`
* `src/test/resources`

You can reconfigure the directory layout any way you want, however.

### Example extension code

There aren't many Dynamic Extension examples yet; more will be coming soon. Look into these projects for code examples:

* <a href="https://github.com/lfridael/example-dynamic-extension">Example Dynamic Extension</a>
* <a href="https://github.com/lfridael/vault/tree/master/vault-api">Vault API</a> (still a Maven project)
* <a href="https://github.com/lfridael/dynamic-extensions-for-alfresco/tree/master/control-panel">Dynamic Extensions control panel</a> (also a Maven project)

## Optional: specifying dependency versions

The Gradle plugin adds compile-time dependencies on Alfresco, Spring Surf Web Scripts and Dynamic Extensions.  

The plugin configures the project to obtain the dependencies from the following Maven repositories:

* The Alfresco repository at <a href="https://maven.alfresco.com/">maven.alfresco.com</a>
* Dynamic Extensions Maven repository at Github.

Change the versions of the dependencies as follows:

```groovy
// The versions shown here are actually the defaults.
useAlfrescoVersion('4.0.e')
useSurfVersion('1.2.0-M3')
useDynamicExtensionsVersion('1.0.0.M4')
```


## Build the project

Build the project:

```bash
gradle clean build
```

Use the <a href="http://www.gradle.org/docs/current/userguide/gradle_daemon.html">Gradle daemon</a> for faster builds:

```bash
gradle clean build --daemon
```

The bundle JAR is placed in `build/libs`.

## Installing the bundle during the build cycle

The Gradle plugin adds an `installBundle` task for installing the bundle during the build cycle.

> The `installBundle` task depends on the standard `build` task from the Java plugin. In other words: `installBundle` makes `build` optional.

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

Invoke the `installBundle` task and pass the username and password through the `-P` command-line options:

```bash
gradle clean installBundle -Pusername=... -Ppassword=...
```

Using command-line options is just one way of providing the username and password to `installBundle`. (In this example `username` and `password` are simply properties of the Gradle `Project` object.)

### Alternative: have the Gradle plugin install the bundle through the filesystem

> It's not recommended to install bundles through both the REST API and the filesystem at the same time. OSGI does not allow the installation of duplicate bundles, so one bundle will overwrite the other.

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

## Planned features for the Gradle plugin

* Create a standalone AMP file use in production. The idea behind using an AMP is to line up the use of Dynamic Extensions with standard Alfresco application management practices.
* Support for writing Alfresco repository extensions in Groovy.

## Manully installing the bundle through the Control Panel

Dynamic Extensions also has a Control Panel interface for managing extensions.

Assuming a standard Alfresco Community installation, with Dynamic Extensions installed, you can access the Control Panel here:
<a href="http://localhost:8080/alfresco/service/dynamic-extensions/">http://localhost:8080/alfresco/service/dynamic-extensions/</a>

<img src="dynamic-extensions-control-panel.png" alt="Dynamic Extensions Control Panel" width="986" height="914"></img>

You can install the bundle either by:

* Uploading the bundle through the Control Panel interface.
* Manually copying the bundle to the bundle installation directory. (The Control Panel shows the location.)

## Summary of bundle installation options

<table>
	<thead>
		<tr>
			<th>Method</th>
			<th>Means</th>
			<th>Bundle stored in</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>Gradle plugin</td>
			<td>
				<code>
				installBundle { toRepository(username: 'username', password: 'password') }
				</code>
			</td>
			<td>Repository</td>
		</tr>
		<tr>
			<td>Gradle plugin</td>
			<td>
				<code>
				installBundle { toDirectory('/path/to/bundle/install/directory') }
				</code>
			</td>
			<td>Filesystem</td>
		</tr>
		<tr>
			<td>Control Panel</td>
			<td>
				Upload bundle file on 'Bundles' page.
			</td>
			<td>Repository</td>
		</tr>
		<tr>
			<td>Filesystem</td>
			<td>
				Copy the bundle manually to the bundle install directory.
			</td>
			<td>Filesystem</td>
		</tr>
	</tbody>
</table>

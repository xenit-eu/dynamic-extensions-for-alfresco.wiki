This page explains how to build Alfresco repository extensions for Dynamic Extensions using the <a href="http://www.gradle.org/">Gradle build system</a>.

> <a href="http://www.gradle.org/get-started">Get started</a> with Gradle if you're not familiar with it yet.

## Alfresco Dynamic Extension Gradle plugin

Dynamic Extensions offers a convenient Gradle plugin for managing projects that create Java and Groovy-based Alfresco repository extensions.

The Gradle plugin offers the following features:

* Automatically add compile dependencies on the Alfresco API and Dynamic Extensions libraries.
* Configure OSGi settings to resolve potential classloading problems when generating CGLIB proxies. (Spring uses CGLIB under the hood to implement AOP and `@Configuration`, for example.)
* Hot-deploy extensions to Dynamic Extensions-enabled Alfresco repositories during the build cycle.

> Repository extensions must be packaged as OSGi bundles. Essentially, OSGi bundles are regular JARs with some OSGI-specific metadata in their manifest. Direct OSGi usage can be tricky, but the Gradle OSGi plugin takes care of the OSGi specifics automatically.

## Configuring the Gradle plugin

> This tutorial contains step-by-step instructions for creating a Gradle build file. You can always refer to the <a href="https://github.com/lfridael/example-dynamic-extension">example-dynamic-extension</a> project for a complete, working example. 

Add the code below to `build.gradle` in your project's directory.

```groovy
buildscript {
  repositories { maven { url 'https://raw.github.com/lfridael/dynamic-extensions-for-alfresco/mvn-repo/' } }
  dependencies { classpath 'nl.runnable.alfresco.dynamicextensions:gradle-plugin:1.0.0.M5' }
}
```

This ensures makes the Alfresco Dynamic Extension plugin is available to the Gradle build.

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

## Optional: specifying Alfresco API and Dynamic Extensions versions

Change the versions of the Alfresco API and Dynamic Extensions as follows:

```groovy
// The versions shown here are the defaults as of 1.0.0.M5
useAlfrescoVersion('4.0.e')
useSurfVersion('1.2.0-M3')
useDynamicExtensionsVersion('1.0.0.M5')
```

The Gradle plugin automatically adds compile dependencies on Alfresco, Spring Surf Web Scripts and Dynamic Extensions. These dependencies are declared non-transitive, meaning that second-level (and beyond) dependencies such as Commons Logging are left out of the compile classpath.

## Adding Spring annotation dependencies

To use Spring's `@Component` and `@Autowired` annotations for bean creation and dependency injection, add the following dependency:

```groovy
dependencies { 
  compile('org.springframework:spring-beans:3.0.0.RELEASE') { transitive = false }
}
```

The next version of the Gradle plugin will add this Spring dependency automatically. For now, you'll have to add it manually.

> Previously, Dynamic Extensions favoured the use of `@javax.annotations.ManagedBean` and `@javax.inject.Inject` Classes for these annotations are still shipped with milestone 5, but will be removed in milestone 6. (The reason for removing the `javax` annotations is that there's no real need for adding libraries for functionality that is already available through the Spring libraries.)

## Example extension code

There aren't many Dynamic Extension examples yet; more will be coming soon. Look into these projects for code examples:

* <a href="https://github.com/lfridael/example-dynamic-extension">Example Dynamic Extension</a>
* <a href="https://github.com/lfridael/groovy-dynamic-extension">Example Groovy Dynamic Extension</a>, explains how to write extensions using the Groovy 2 runtime.
* <a href="https://github.com/lfridael/backstage">Backstage</a>, a framework for running background tasks in Alfresco repositories
* <a href="https://github.com/lfridael/frontstage">Frontstage</a>, access Alfresco repositories through JavaScript clients.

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

You can now use the Dynamic Extensions Control Panel to install the bundle manually. See the last section of this page for information on the Control Panel.

## Installing the bundle during the build cycle

The Gradle plugin adds an `installBundle` task for installing the bundle during the build cycle.

> The `installBundle` task depends on the standard `build` task from the Java plugin. In other words: `installBundle` automatically executes `build`.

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

This approach uses the Bundle REST API, which requires an admin-level account.

Invoke the `installBundle` task and pass the username and password through the `-P` command-line options:

```bash
gradle clean installBundle -Pusername=... -Ppassword=...
```

> Using the `-P` command-line option is just one way of providing the username and password to `installBundle`. In this example `username` and `password` become properties of the Gradle `Project` object.

## Planned features for the Gradle plugin

* Build option for creating standalone AMP files from Dynamic Extension projects. The idea behind using an AMP is to line up the use of Dynamic Extensions with standard Alfresco application management practices.
* Different API for specifying Alfresco and Dynamic Extensions dependencies.
* Factor out bundle installation into separate plugin.

## Manully installing OSGi bundles through the Control Panel

Aside from the Bundle REST API, Dynamic Extensions also offers a Control Panel UI for managing extensions.

Assuming a standard Alfresco Community installation with Dynamic Extensions installed you can access the Control Panel here:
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
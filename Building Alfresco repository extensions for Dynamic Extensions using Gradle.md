This page explains how to build Alfresco repository extensions for Dynamic Extensions using the <a href="http://www.gradle.org/">Gradle build system</a>.

> <a href="http://www.gradle.org/get-started">Get started</a> with Gradle if you're not familiar with it yet.

## Alfresco Dynamic Extension Gradle plugin

Dynamic Extensions offers a convenient Gradle plugin for managing Java (or Groovy) projects that create Alfresco repository extensions.

The Gradle plugin has the following features:

* Automatically add compile dependencies on the Alfresco API and Dynamic Extensions libraries.
* Configure OSGi settings to resolve potential classloading problems when generating CGLIB proxies. (Spring uses CGLIB under the hood to implement AOP and `@Configuration`, for example.)
* Hot-deploy extensions to Dynamic Extensions-enabled Alfresco repositories during the build cycle.

> Repository extensions must be packaged as OSGi bundles. Essentially, OSGi bundles are regular JARs with some OSGI-specific metadata in their manifest. Direct OSGi usage can be tricky, but the Gradle OSGi plugin takes care of the OSGi specifics automatically.

## Configuring the Gradle plugin

> This tutorial contains step-by-step instructions for creating a Gradle build file. You can always refer to the <a href="https://github.com/lfridael/example-dynamic-extension">example-dynamic-extension</a> project for a complete, working example. 

Add the code below to `build.gradle` in your project's directory.

```groovy
buildscript {
    repositories {
    	jcenter()
    }
    dependencies {
        classpath group: 'com.github.dynamicextensionsalfresco', name: 'gradle-plugin', version: '1.1.+'
    }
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

To override dependency versions or your local test repository, add this configuration block:

```groovy
alfrescoDynamicExtensions {
    repository {
        endpoint {
            host = 'localhost'
            port = '8080'
            serviceUrl = '/alfresco/service'
        }
        authentication {
            username = project.hasProperty('username') ? project.username : 'admin'
            password = project.hasProperty('password') ? project.username : 'admin'
        }
    }
    versions {
        dynamicExtensions = '1.1.0'
        alfresco = '5.0.a'
    }
}
```

The Gradle plugin automatically adds compile dependencies on Spring Surf Web Scripts and Dynamic Extensions. These dependencies are declared non-transitive, meaning that second-level (and beyond) dependencies such as Commons Logging are left out of the compile classpath.

_to stick to the default values, omit that part of the configuration_

## Example extension code

There aren't many Dynamic Extension examples publicly available. Look into this project for examples:

* <a href="https://github.com/laurentvdl/example-dynamic-extension">Example Dynamic Extension</a>

## Build the project

Build the project:

```bash
gradle clean build
```

Use the <a href="http://www.gradle.org/docs/current/userguide/gradle_daemon.html">Gradle daemon</a> for much faster builds:

```bash
gradle clean build --daemon
```
Or more convenient, create a gradle.properties file in _~/.gradle/gradle.properties_ containing:
```bash
org.gradle.daemon=true
```
This will enable the daemon by default.

The bundle JAR is placed in `build/libs`.

You can now use the Dynamic Extensions Control Panel to install the bundle manually. See the last section of this page for information on the Control Panel.

## Installing the bundle during the build cycle

The Gradle plugin adds an `installBundle` task for installing the bundle during the build cycle.

> The `installBundle` task depends on the standard `jar` task from the Java plugin. In other words: `installBundle` automatically executes `jar`.


This approach uses the Bundle REST API, which requires an admin-level account.

Invoke the `installBundle` task and optionally, pass the username and password through the `-P` command-line options:

```bash
gradle installBundle -Pusername=... -Ppassword=...
```

The default credentials are admin:admin.

> Using the `-P` command-line option is just one way of providing the username and password to `installBundle`. In this example `username` and `password` become properties of the Gradle `Project` object.

To create a custom installBundle task that can deploy dependencies, configure a dependency configuration and add a type definition.

```groovy
configurations {
    install
}

dependencies {
  compile 'javax.servlet:servlet-api:2.5'

  install 'org.scala-lang:scala-library:2.10.3' // our custom scope
}

task installDependencies(type: InstallBundle) {
    configuration = configurations.install
}
```

## Package dynamic extensions as AMP file:

Gradle makes this straightforward:

```groovy
task amp(type: Zip, dependsOn: jar) {
    from(jar.outputs.files) {
        into('config/dynamic-extensions/bundles/')
    }
    from(file('etc/module.properties'))

    from("$project.rootDir/lib/jdom-1.0.jar") {
        into('lib')
    }

    baseName = 'my-dynamic-extension-packaged'
    extension 'amp'
    destinationDir = file("$buildDir/amps")
}

```

## Manually installing OSGi bundles through the Control Panel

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

## CallWebScript

This task can be usefull to integrate any custom webscript into your build cycle:
```groovy
task runTests(type: CallWebScript) {
    url = 'testrunner/run'
    method = 'POST'
    jsonBody = [tests: '*']
}
```
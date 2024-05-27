# Gradle Configuration for `dev.openrune.bootstrap` Plugin

This guide will help you set up the `dev.openrune.bootstrap` plugin in your Gradle project.

## settings.gradle

Configure your `settings.gradle` file as follows:

### For Kotlin DSL

```kotlin
pluginManagement {
    repositories {
        gradlePluginPortal()
        maven("https://raw.githubusercontent.com/OpenRune/hosting/master")
    }
}
```

### For Groovy DSL

```groovy
pluginManagement {
    repositories {
        gradlePluginPortal()
        maven("https://raw.githubusercontent.com/OpenRune/hosting/master")
        mavenLocal()
    }
}
```

## build.gradle

Add the plugin to your \`build.gradle\` file:

### For Kotlin DSL

```kotlin
plugins {
    id("dev.openrune.bootstrap") version "1.3"
}
```

### For Groovy DSL

```groovy
plugins {
    id 'dev.openrune.bootstrap' version '1.3'
}
```

## Configuring the Plugin

Below is an example of how to configure the plugin using the `BootstrapPluginExtension`. This setup includes setting various properties and utilizing the GitHub configuration block:

```kotlin
configure<BootstrapPluginExtension> {
    downloadRoot.set("https://openrune.com/client/")
    
    // Configure GitHub ot ftp settings
    github {

    }

    ftp {
    }
}
```

## Plugin Configuration Properties

Here are the explanations for the plugin configuration properties:

- **storeOldVersions**: Determines whether to store old versions of your client. This is useful for keeping historical versions based on the version specified in your build configuration.
  - Default: `false`

- **bootstrapTemplate**: Allows you to replace the default bootstrap template with a custom one. This can be useful if you need to modify the bootstrap process with specific settings or styles.
  - Default: [Bootstrap Template](https://raw.githubusercontent.com/OpenRune/OpenRune-Bootstrap/main/src/main/resources/bootstrap.template)
  - Example template location: [Bootstrap Template](https://raw.githubusercontent.com/OpenRune/OpenRune-Bootstrap/main/src/main/resources/bootstrap.template)

- **storeLocation**: Sets the location where temporary files are stored. Changing this can help organize and manage temporary build files more effectively.
  - Default: A directory in the system's application data path, named after your project (\${project.name}/)

- **buildType**: Defines the naming convention for the build type of the client. This is particularly useful for managing different stages of development like live, beta, and development versions separately.
  - Default: "live"
  - Examples: "live", "beta", "dev"

- **downloadRoot**: Specifies the root URL where your client files are hosted. This should point to the location where clients can download the necessary files.
  - Default: "https://repo.example.com"
  - Example: "https://openrune.com/client/"

These properties help tailor the building and deployment process to suit your specific requirements, enhancing the automation and management of your project.

You can find more detailed configurations and explanations for FTP and GitHub settings on their respective new wiki pages:

- [Configure GitHub Settings](https://github.com/OpenRune/OpenRune-Bootstrap/wiki/Github)
- [Configure FTP Settings](https://github.com/OpenRune/OpenRune-Bootstrap/wiki/FTP)

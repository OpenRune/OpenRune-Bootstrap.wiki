## Configuring GitHub Uploads

To configure GitHub settings for uploading, use the `github` block within the `BootstrapPluginExtension`. This setup is particularly useful for managing GitHub repository uploads directly from your Gradle build script.

Here's how you configure the GitHub block:

```kotlin
configure<BootstrapPluginExtension> {
    // Configure GitHub settings using the github block
    github {
        // Set the GitHub token. Typically, you retrieve this from environment variables for security reasons.
        token = System.getenv("GH_TOKEN") ?: ""

        // Specify the GitHub repository URL where the files will be uploaded
        repoURL = "https://github.com/OpenRune/hosting.git"
    }
} 
```

### Additional Notes

* Ensure that the GitHub token (GH_TOKEN) is set in your environment variables to avoid hardcoding sensitive information in your build scripts.
* The repoURL should point to the exact repository on GitHub where you want to upload or manage files through automated scripts.

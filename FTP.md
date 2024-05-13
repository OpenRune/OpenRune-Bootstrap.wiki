## Configuring FTP Uploads

To configure FTP settings for uploading, you can define an extension function within your Kotlin code. This setup is particularly useful for managing FTP uploads directly from your application.

Here's how you can define the FTP settings:

```kotlin
ftp {
        ftpServer = "openrune.com"
        ftpUser = "clientnew@valorrsps.com"
        ftpPassword = System.getenv("FTP_PASSWORD") ?: ""
    }
```
### Additional Notes

* Ensure that the FTP password is securely managed. In the example, it retrieves the password from an environment variable (`FTP_PASSWORD`) to avoid hardcoding sensitive information in your code.
* The `ftpServer`, `ftpUser`, and `ftpPassword` fields should be replaced with your actual FTP server details.
* If your FTP server uses a different port than the default (21), you can specify it in the `ftpPort` field.
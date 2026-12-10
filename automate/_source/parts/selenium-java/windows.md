**Java on Windows:** run Gradle as `.\gradlew.bat browserstackTest` (or `gradle browserstackTest`);
Maven as written. Current SDK version:
`[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; (Invoke-RestMethod https://repo1.maven.org/maven2/com/browserstack/browserstack-java-sdk/maven-metadata.xml).metadata.versioning.release`.

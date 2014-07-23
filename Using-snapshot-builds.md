For maintainers/deployers of the java-client-api, we've incorporated the method from this
[stackoverflow answer](http://stackoverflow.com/questions/14013644/hosting-a-maven-repository-on-github/14013645#14013645)

This means that clients of the java-client-api that wish to use snapshot builds can reference:

<repositories>
    <repository>
        <id>YOUR-PROJECT-NAME-mvn-repo</id>
        <url>https://raw.github.com/YOUR-USERNAME/YOUR-PROJECT-NAME/mvn-repo/</url>
        <snapshots>
            <enabled>true</enabled>
            <updatePolicy>always</updatePolicy>
        </snapshots>
    </repository>
</repositories>

in Maven projects.  In gradle projects, you can include

repositories {
    maven { url "https://raw.github.com/marklogic/java-client-api/mvn-repo" }
}

and 

dependencies {
    compile('com.marklogic:client-api-java:3.0-SNAPSHOT')
}


in your repository block, and


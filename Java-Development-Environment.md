
1. Get wildfly server https://www.wildfly.org/downloads/ , version 26.1.3.Final supports old servlets
2. Make the following change in standalone/configuration/standalone.xml <br/>
`<deployment-scanner  auto-deploy-exploded="true"></deployment-scanner>`

3. Activating a user : bin\add-user.bat ; enable admin account
4. create a folder named gradle_plugins and add the jar corresponding to `mx.com.inftel.wildfly(https://plugins.gradle.org/plugin/mx.com.inftel.wildfly` attached along with the release.
5. Sample build.gradle file

```
buildscript {
    dependencies {
        classpath files("plugin_gradle/wildfly-gradle-plugin-1.0.2.jar")
    }
}
plugins {
    id 'java'
    id 'war'
}

apply plugin: 'mx.com.inftel.wildfly'

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(8)
    } 
}

sourceSets {
    main {
        java {
            srcDirs = ['src']
        }
        resources {
            srcDirs = []
        }
    }
}


war {
    from('src') {
        into 'WEB-INF/classes'
    }
    webAppDirectory = file('WebContent')
    duplicatesStrategy = DuplicatesStrategy.EXCLUDE
}

dependencies {
    implementation fileTree(dir:"WebContent/WEB-INF/lib", include: "*.jar")
}

wildfly {
    username = "admin"
    password = "admin"
    deployment = "build/libs/exploded/TestProject.war"
    persistent = false
}
 
def explodedWar = tasks.register("explodedWar", Copy) {
    group = "build"
    into("build/libs/exploded/TestProject.war")
    with(tasks.named('war').get())
}

tasks.wildflyDeploy.configure {
    dependsOn(explodedWar)
}

tasks.register("wd") {
    dependsOn("wildflyDeploy")
}
tasks.register("wu") {
    dependsOn("wildflyUndeploy")
}


// Exploding manually without plugin -----------------------------------
/*
task explodedWar(type: Sync) {
    into "${buildDir}/exploded/TestProject.war"
    with war
}

task deployExploded(type: Sync) {
    dependsOn explodedWar

    def wildFlyDeployDir = file(
        'C:\\Users\\X\\Downloads\\wildfly-26.1.3.Final\\wildfly-26.1.3.Final\\standalone\\deployments'
    )

    from("$buildDir/exploded/TestProject.war")
    into(new File(wildFlyDeployDir, "TestProject.war"))

    doLast {
        new File(wildFlyDeployDir, "TestProject.war.dodeploy").createNewFile()
    }
}
*/
```
Now using the command `gradle wd` and `gradle wu` we can deploy and undeploy application.





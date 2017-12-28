Boring Framework is the original web framework built on the Servlet Api. The name "Boring Framework" comes from my graduate thesis -- It's so boring develop the project.

# Latest Release

The current latest version is [v1.0.0](https://github.com/pengcheng789/boring-framework/releases/tag/v1.0.0).

# Example

The wiki will show how to build a war package via a simple example to use Boring Framework by the following steps.

## Publish To Maven Local 

There are two resources of Boring Framework -- [source code](https://github.com/pengcheng789/boring-framework) or [jar library](https://github.com/pengcheng789/boring-framework/releases) -- that can built in your project.

### Use Jar Library

* Open terminal and type the command under below to download jar library. 
```
$ wget https://github.com/pengcheng789/boring-framework/releases/download/v1.0.0/boring-framework-1.0.0.tar.gz
```

* Extract the jar files to `${HOME}/.m2/repository`.
```
$ tar -zxvf boring-framework-1.0.0.tar.gz -C ~/.m2/repository
```

* It's OK!

### Use Source Code

* Clone the git repository to local.
```
$ git clone https://github.com/pengcheng789/boring-framework.git
```

* Change directory to `boring-framework`
```
$ cd boring-framework
```

* Build and publish to maven local
```
$ ./gradlew build publishToMavenLocal
```

* It's OK!

## Create a Project

Whatever any ways you use to let Boring Framework publish to maven local, you can initialize a project now. If not, you should go back [Publish To Maven Local](https://github.com/pengcheng789/boring-framework/wiki/_new#publish-to-maven-local) and choose a way to publish.

Now, let's create a project named `Hello` step by step. Because of using [gradle](https://gradle.org/) as build tool, we should [install gradle](https://gradle.org/install/). Please follow the [official document](https://gradle.org/install/) to install gradle. Or, you can use [maven](https://maven.apache.org/) if you like.

If all done, let's start.

* Create a project directory and enter the directory.
```
$ mkdir hello && cd hello
```

* Create a gradle build file.
```
$ vi build.gradle
```
```
apply plugin: 'war'

repositories {
    mavenLocal()
    mavenCentral()
}

dependencies {
    compile 'top.pengcheng789.java:boring-framework:1.0.0'  // Add Boring Framework dependency.
}

// And then save and exit.
```

* Apply Gradle Wrapper (It's no necessary to do that, but it's best practices when use gradle).
```
$ gradle wrapper
```

* Create the product structure.
```
$ mkdir -p src/main/{java,resources}
```

* Create the java package (`com.hello`).
```
$ mkdir -p src/main/java/com/hello
```

* Create Boring Framework configuration file (It's a importance step to use Boring Framework).
```
$ vi src/main/resources/boring.properties
```
```
boring.app.base_package = com.hello     // In this example, the base package is com.hello.

// And then save and exit.
```

* Create a Controller.
```
$ vi src/main/java/com/hello/HomeController.java
```
```
package com.hello;

import top.pengcheng789.java.boring.annotation.Action;
import top.pengcheng789.java.boring.annotation.Controller;
import top.pengcheng789.java.boring.bean.Data;

@Controller
public class HomeController {

    @Action(method = Action.RequestMethod.GET, path = "/")
    public Data index() {
        Data<String> data = new Data<>();
        data.setModel("Hello World!");
        return data;
    }
}

// And then save and exit.
```

* Build a war package
```
./gradlew build
```

## Deploy

If you done all of steps without error, you will find the war package in `${project}/build/lib` directory. And then, copy the war package to `${tomcat_base_directory}/webapps/` directory and restart tomcat.

When the tomcat restart completed, you can open (http://localhost:8080/hello)

# To Be Continue
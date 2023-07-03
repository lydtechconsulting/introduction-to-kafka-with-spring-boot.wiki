## Frequently Asked Questions in An Introduction To Kafka With Spring Boot

## General Questions
### Getting Help with the Course

You have a number of options for getting help with your Introduction to Kafka with Spring Boot course. See [this page](https://github.com/springframeworkguru/spring5webapp/wiki/Getting-Help-With-the-Course) for how to get help.

### Which IDE Should I Use

Please see this [page](https://github.com/springframeworkguru/spring5webapp/wiki/Which-IDE-to-Use%3F) for IDE related questions.

### Which Java Version

See this [page](https://github.com/springframeworkguru/spring5webapp/wiki/Java-Version) for questions related to which Java version to use.

### Enable Lombok Annotations

Ensure annotation processing is turned on in Intellij.  Without this the IDE will not be able to compile the project.  To do so:

1. In IntelliJ **Preferences** expand the **Build, Execution, Deployment** node.
1. On the right pane of the **Compiler** / **Annotation Processor** dialog box, ensure **Enable annotation processing** check box is checked.

## Common Problems and FAQs

[temp](https://github.com/lydtechconsulting/introduction-to-kafka-with-spring-boot/wiki#temp)


* [Getting error - Whitelabel Error Page - This application has no explicit mapping for /error...](https://github.com/lydtechconsulting/introduction-to-kafka-with-spring-boot/wiki#getting-error---whitelabel-error-page---this-application-has-no-explicit-mapping-for-error)
* [Project wont start. Getting error: java.net.BindException: Address already in use](https://github.com/springframeworkguru/spring5webapp/wiki#project-wont-start-getting-error--javanetbindexception-address-already-in-use)
* [Database tables missing in H2 Database console.](https://github.com/springframeworkguru/spring5webapp/wiki#database-tables-missing-in-h2-database-console)
* [Multi-Module Maven Project has error 'can't find Main class'](https://github.com/springframeworkguru/spring5webapp/wiki#multi-module-maven-project-has-error-cant-find-main-class)
* [Getting an error, but cannot find what is different from lesson source code.](https://github.com/springframeworkguru/spring5webapp/wiki#getting-an-error-but-cannot-find-what-is-different-from-lesson-source-code)
* [Error - java.lang.NoClassDefFoundError: javax/xml/bind/JAXBException](https://github.com/springframeworkguru/spring5webapp/wiki#error---javalangnoclassdeffounderror-javaxxmlbindjaxbexception)
* [JUnit 5 Tests are not running from Maven](https://github.com/springframeworkguru/spring5webapp/wiki#junit-5-tests-are-not-running-from-maven)
* [Spring Pet Clinic - CSS is not rendered, page is not styled.](https://github.com/springframeworkguru/spring5webapp/wiki#spring-pet-clinic---css-is-not-rendered-page-is-not-styled)
* [Error 'No qualifying Bean of type [Java class name] found for dependency...'](https://github.com/springframeworkguru/spring5webapp/wiki#error-no-qualifying-bean-of-type-java-class-name-found-for-dependency)
* [CircleCI Maven Error - The forked VM terminated without properly saying goodbye. VM crash or System.exit called?](https://github.com/springframeworkguru/spring5webapp/wiki#circleci-maven-error---the-forked-vm-terminated-without-properly-saying-goodbye-vm-crash-or-systemexit-called)
* [How to use the source code of the course?](https://github.com/springframeworkguru/spring5webapp/wiki#how-to-use-the-source-code-of-the-course)
* [Video quality is not good or video is blur](https://github.com/springframeworkguru/spring5webapp/wiki#video-quality-is-not-good-or-video-is-blur)
* [Compilation error in project when using Gradle in Intellij](https://github.com/springframeworkguru/spring5webapp/wiki#compilation-error-in-project-when-using-gradle-in-intellij)
* [Maven executable not found at: <MAVEN_PATH>\bin\mvn.bat](https://github.com/springframeworkguru/spring5webapp/wiki#maven-executable-not-found)
* [How to display mappings of incoming requests to controller handler methods in IntelliJ Console?](https://github.com/springframeworkguru/spring5webapp/wiki#how-to-display-mappings-of-incoming-requests-to-controller-handler-methods-in-intellij-console)
* [Spring Pet Clinic in Java 8 Unable to find main class](https://github.com/springframeworkguru/spring5webapp/wiki#spring-pet-clinic-in-java-8-unable-to-find-main-class)
* [The Tomcat connector configured to listen on port 8080 failed to start. The port may already be in use or the connector may be misconfigured](https://github.com/springframeworkguru/spring5webapp/wiki#the-tomcat-connector-configured-to-listen-on-port-8080-failed-to-start-the-port-may-already-be-in-use-or-the-connector-may-be-misconfigured)
* [Cannot prepare the release because you have local modifications: pom.xml:modified](https://github.com/springframeworkguru/spring5webapp/wiki#cannot-prepare-the-release-because-you-have-local-modifications-pomxml-modified)
* [Getting error cannot find templates](https://github.com/springframeworkguru/spring5webapp/wiki/#getting-error-cannot-find-templates)

### FAQs

#### Getting error - Whitelabel Error Page - This application has no explicit mapping for /error...
This is a generic error page generated by Spring Boot. The root cause can be many different things.

If you see this web page, you need to view the Spring Boot console messages to determine the root cause.

#### Project wont start. Getting error: java.net.BindException: Address already in use
May see in console log:
```
***************************
APPLICATION FAILED TO START
***************************

Description:

The Tomcat connector configured to listen on port 8080 failed to start. The port may already be in use or the connector may be misconfigured.

Action:

Verify the connector's configuration, identify and stop any process that's listening on port 8080, or configure this application to listen on another port.
```

This means another application is already running on port 8080. You need to find and stop the other application.

#### How to Compare Branches

Getting an error, but cannot find what is different from lesson source code.
Sometimes it can be a very small difference. You can use Git to report the differences between your code and the example source code for the lesson.

Note: This will only work if you have forked the original source code example to your GitHub repository.

1. Commit all of your changes.
1. Add remote for original repo - `git remote add kafkaRepo github_url`
1. Fetch remote - `git fetch kafkaRepo`
1. Run diff - `git diff HEAD..kafkaRepo/main` <- update branch name from `main` to desired branch for lesson

#### JUnit 5 Tests are not running from Maven

There are several reasons for this, and a lot of bad advice on the internet.

Please see this [blog post!](https://springframework.guru/why-your-junit-5-tests-are-not-running-under-maven/)

#### Error 'No qualifying Bean of type [Java class name] found for dependency...'

Spring is looking for a bean of a specific type in the context, but is unable to find it. Error is because Spring has not been configured to create a bean for the Java class indicated in the message.

This may be due to several different reasons, but when troubleshooting - keep in mind Spring is telling you that Java class is missing from the context. You need to tell Spring to create a bean of that type.

Try the following:

Make sure you have a bean of the type configured.
Is the missing Java class annotated with a Spring stereotype - @Component, @Controller, @RestController, @Service, @Repository?
Or has the bean been declared in a Java configuration class using the @Bean annotation?
Is the package of the Java class or configuration class being scanned?
By default, Spring Boot will do a component scan of the package of the main application class, and all sub-packages. A common mistake is to create a package outside of this package structure. (thus, Spring does not 'see' the configuration)
If the component is not under the package of the main application class, use the @ComponentScan annotation. See this [link](https://springframework.guru/spring-component-scan/) for additional information.

#### How to use the source code of the course?

Source code for this course is in Github. Code-centric lectures have a Resources Available link on the Udemy player.

On clicking it, you will find Starting Source and Ending Source links for that Lecture. Starting Source points to the Github repo branch that contains the starter code for the lecture. Ending Source points to the Github repo branch that contains the final code of the lecture. To get the best out of the course:

* Fork/clone the repo.
* Checkout the Starting Source branch
* Write the code along with the lecture.
* If you get stuck, refer the Ending Source

#### Video quality is not good or video is blur

Videos go through quality checks before getting uploaded to Udemy. Therefore, if your viewing experience is not good, it might be due to the following reasons:

* Low Internet Bandwith: Check your Internet Connectivity because Udemy will serve video in lower resolution for low Internet bandwidth.
* Incorrect settings in Udemy Video Player: Adjust video quality in Udemy Video Player. Click the gear icon on the bottom-right corner of the player, and select resolutions of 360p, 480p, 720p and 1080p for the video quality.
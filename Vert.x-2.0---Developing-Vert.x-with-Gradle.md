# Developing Vert.x modules with Gradle

In this HOWTO we'll show you how to develop a Vert.x project using Gradle.

# Fork and clone the template project

We provide a template Gradle project which you can clone to get you started.

The template project is here: https://github.com/vert-x/vertx-gradle-template

Fork it in github, then clone it locally

    git clone https://github.com/<your_user_name>/vertx-gradle-template.git my-vertx-module

Where `my-vertx-module` is the name you want to give your project.

Let's run the tests to make sure everything is working

    cd my-vertx-module
    ./gradlew test

You should use the Gradle Wrapper (`./gradlew`) to run all Gradle tasks. Take a look at `build.gradle` for a list of the available tasks.

# Setup your IDE

You can use the `idea` and `eclipse` Gradle plugins to create the project files for your IDE

    ./gradlew idea

Or

    ./gradlew eclipse

Once the IDE files have been created you can open the project in your IDE.

Note: You can run the `idea` or `eclipse` tasks again if you change your project dependencies - in this way the IDE project files will be brought up-to-date.

> "You may have to tell your IDE to use Java source compatibility level of Java 7, as Maven seems to default to Java 5 (!)"

# Next steps

Now you've got the project all set-up and running, it's time to [explore the project](https://github.com/vert-x/vert.x/wiki/Vert.x-2.0---Exploring-the-Example-Project) itself.


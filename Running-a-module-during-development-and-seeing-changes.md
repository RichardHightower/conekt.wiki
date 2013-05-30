When developing a Vert.x module, especially if it has a web interface, it's useful to have your module running and have it automatically pick up any changes in classes or other resources in the module without you having to rebuild.

Vert.x now supports this! (Vert.x 2.0 latest master).

To get this just open your Vert.x project in your IDE as normal. Then, in another window run your module using  a command line like:

    vertx runmod com.yourcompany~your-module~1.0-SNAPSHOT -cp <classpath>

Where `<classpath>` is a classpath where it will look for the resources of your project. In the case of a standard Maven project running in IntelliJ IDEA you want to add the `src/main/resources` and `src/test/resources` directories and the `out/production/<intellij_mod_name>` and the `out/test/<intellij_mod_name>` to the classpath.

An example would be:

    vertx runmod io.vertx~mod-web-server~2.0.0-beta3-SNAPSHOT -cp src/main/resources/:src/test/resources/:out/production/mod-web-server/:out/test/mod-web-server/

This should also work with Eclipse by subsituting the out directory for wherever Eclipse copies compiled files to (`bin` directory?)

Then just edit your files in your IDEA and when they're saved/compiled the module should be automatically restarted with your changes.
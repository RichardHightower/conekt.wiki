* Fresh clone of the repo
* Update version number in `build.xml` and `VertxMgr.java`
* Run test suite
    (you will need a MongoDB instance on localhost as well as sendmail listening on port 25)
    `ant tests` 
    Verify all tests pass
* Run eventbus qunit tests. 
    `cd src/tests/client/eventbus`
    `vertx run server.js`
    Point browser at http://localhost:8181
    Verify all tests pass
* Run all SockJS protocol and qunit tests
    See SockJS website for info on how to do this.
* Build the distro
    `ant dist`
* Unzip the distro `target\vertx-XXX.tar.gz` in a clean place.
* Test all the examples in the `examples` directory.
    Read the READMEs there



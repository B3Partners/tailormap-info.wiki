# Here is some documentation for developers

## Extra information for print
https://gist.github.com/mtoonen/5b97b82255b8e6ae39ac
## Extra layers for print
https://gist.github.com/mtoonen/7463484c8a70578a2e40

## unit testing

Unit tests run as part of the normal build cycle, if you want to run them separately use the following command: `mvn test`. A large amount of database unit testing was introduced in [PR 446](/Tailormap-geocms/Tailormap/pull/446). These tests use a HSQLDB database. Unit tests have a naming convention of `<Classname>Test.java`, deviating from this convention may lead to unexpected test runs.

## integration testing

[PR 505](/Tailormap-geocms/Tailormap/pull/505) introduced the possibility to run integration tests of the viewer component. By default these tests only run on Travis-CI using the `travis-ci` profile. It is possible to run these tests locally by using the following command: `mvn verify -Ptravis-ci` from the viewer directory. You may want to change the database params in `viewer/src/test/resources/postgres.properties` to match your environment.

While creating/developing more tests it can be useful to have tomcat running, you can do this using the command `mvn package tomcat7:run -Ptravis-ci`. This will enable you to run tests from your ide, an example test is available in [viewer/src/test/java/nl/b3p/viewer/ViewerIntegrationTest.java](/blob/master/viewer/src/test/java/nl/b3p/viewer/ViewerIntegrationTest.java)

Integration tests have a naming convention of `<ClassOrProcessOrComponentname>IntegrationTest.java`, deviating from this convention may lead to unexpected test runs.

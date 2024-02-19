# Java

### Messing with spring-boot

In `spring-boot/spring-boot-tests/spring-boot-integration-tests/spring-boot-server-tests`,
You have to change this to listen on port 8080, or likely supply a config for it. Then you can do:

    ../../../gradlew buildApps && java -jar ./build/spring-boot-server-tests-app/build/libs/spring-boot-server-tests-app-tomcat.jar output.txt

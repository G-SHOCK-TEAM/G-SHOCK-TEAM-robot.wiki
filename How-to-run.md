1. Build project -> mvn clean package
2. Run a command ->  java -jar robot-service/target/dependency/webapp-runner.jar robot-service/target/robot-service-1.0.war 

3. For now (29.08.2016) You have to clone repo, checkout on FEATURE_PARSER branch, and run program from Main class in robot-logic package.

============================================
LAUNCHING ROBOT LOGIC (SERVER)
============================================
1. git pull, git checkout PARSER_CHANGES_V2 (I hope it will be merged with _master of puppets_ soon.
2. mvn clean package
3. java -jar robot-logic/target/dependency/webapp-runner.jar robot-logic/target/robot-logic-1.0-SNAPSHOT.war

If you want to use sonar-scanner command, run: mvn clean at first. Jacoco files and other stuff cause many bugs and code smells.
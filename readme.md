Student Management System

This is a simple Java application developed
to demonstrate Jenkins Continuous Integration.

Features:
1. Display student details.
2. Calculate student results.
3. Execute test cases using JUnit.
4. Build the application using Maven.

## Jenkins

Create a Jenkins Pipeline job that points to this repository and uses the
repository's `Jenkinsfile`. Configure the agent with Java 21 or later and
Maven available on `PATH`. The pipeline runs `mvn -B clean verify`, publishes
the JUnit test results, and archives the generated JAR.
pipeline {
    agent any

    stages {
        stage('Build and Test') {
<<<<<<< HEAD
         stage('Display Name') {
    steps {
        echo 'Student Name: Arun'
        echo 'Project: Student Management System'
    }
=======
            steps {
                bat 'mvn clean verify'
            }
        }

        stage('Student Portal Console Output') {
            steps {
                echo '==== Student portal console output ===='
                echo ''
                echo 'STUDENT MANAGEMENT SYSTEM'
                echo '-------------------------'
                echo ''
                echo 'Student Name: Arun'
                echo 'Register Number: 101'
                echo 'Marks: 75'
                echo 'Result: PASS'
            }
        }

        stage('Archive JAR') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar'
>>>>>>> 9b82f11 (Added student console output)
            }
        }
    }
}
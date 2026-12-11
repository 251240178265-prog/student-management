pipeline {
agent any

stages {
    stage('Build and Test') {
        steps {
            bat 'mvn clean package'
        }
    }

    stage('Display Name') {
        steps {
            echo 'STUDENT MANAGEMENT SYSTEM'
            echo '-------------------------'
            echo 'Student Name: Arun'
            echo 'Register Number: 101'
            echo 'Marks: 75'
            echo 'Result: PASS'
        }
    }
}

}
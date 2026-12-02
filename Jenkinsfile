pipeline {
    agent {
        label 'windows'
    }
    parameters {
        string(name:'BASE_URL', defaultValue:'https://www.saucedemo.com/')
        string(name:'USERNAME', defaultValue:'standard_user')
        string(name:'PASSWORD', defaultValue:'secret_sauce')
    }
    stages {
        stage('Connect Git Hub Repo') {
            steps {
                dir('play') {
                    git url: 'https://github.com/chopparla-balaji/Playwright-E2E-Automation-Framework',
                    branch: 'main'
                }
            }
        }
        stage('Install Packages') {
            steps {
                dir('play') {
                    bat 'npm install'
                    bat 'npx playwright install'
                }
            }
        }
        stage('Execute playwright Automation Test Scripts') {
            steps {
                dir('play') {
                    withEnv([
                        "BASE_URL=${params.BASE_URL}",
                        "USERNAME=${params.USERNAME}",
                        "PASSWORD=${params.PASSWORD}"
                    ]) {
                        bat 'npx playwright test tests/'
                    }
                }
            }
        }
    }
}
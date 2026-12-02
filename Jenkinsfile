pipeline {
    agent {
        label 'windows'
    }
    parameters {
        string(name:'BASE_URL', defaultValue:'https://www.saucedemo.com/')
        string(name:'TEST_USERNAME', defaultValue:'standard_user')
        string(name:'PASSWORD', defaultValue:'secret_sauce')
    }
    stages {
        stage('Connect GitHub Repository') {
            steps {
                dir('playwright') {
                    git url: 'https://github.com/chopparla-balaji/Playwright-E2E-Automation-Framework',
                    branch: 'main'
                }
            }
        }
        stage('Install Packages') {
            steps {
                dir('playwright') {
                    bat 'npm install'
                    bat 'npx playwright install'
                }
            }
        }
        stage('Execute Playwright Automation Test Scripts') {
            steps {
                dir('playwright') {
                    withEnv([
                        "BASE_URL=${params.BASE_URL}",
                        "TEST_USERNAME=${params.TEST_USERNAME}",
                        "PASSWORD=${params.PASSWORD}"
                    ]) {
                        bat 'npx playwright test tests/'
                    }
                }
            }
        }
    }
    post {
        always {
            archiveArtifacts artifacts: 'playwright/playwright-report/**', allowEmptyArchive: true
        }
    }
}

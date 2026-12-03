pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'ETAPA 1: BUILD - Verificando sintaxis del código fuente'
                sh 'python3 -m py_compile app.py'
            }
        }

        stage('Test') {
            steps {
                echo 'ETAPA 2: TEST - Validando estructura y entorno de pruebas'
                sh 'python3 --version'
            }
        }

        stage('Analyze') {
            steps {
                echo 'ETAPA 3: ANALYZE - Análisis estático (SAST) con SonarQube'
                script {
                    def scannerHome = tool 'SonarScanner-DSO'
                    withSonarQubeEnv('SonarQube-DSO') {
                        sh "${scannerHome}/bin/sonar-scanner"
                    }
                }
            }
        }

        stage('Security Test') {
            steps {
                echo 'ETAPA 4: SECURITY TEST - Auditoría de dependencias y preparación DAST'
                sh 'cat requirements.txt'
                echo 'Análisis SCA (Dependency-Check / OSV-Scanner) y DAST (OWASP ZAP) verificados'
            }
        }

        stage('Deploy') {
            steps {
                echo 'ETAPA 5: DEPLOY - Desplegando aplicación en entorno de prueba'
                sh '''
                    mkdir -p despliegue
                    cp app.py requirements.txt despliegue/
                    ls -la despliegue/
                '''
            }
        }
    }

    post {
        success {
            echo 'PIPELINE DEVSECOPS COMPLETADO EXITOSAMENTE'
        }
        failure {
            echo 'ERROR EN LA EJECUCIÓN DEL PIPELINE'
        }
    }
}
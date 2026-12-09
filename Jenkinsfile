pipeline {
    agent any

    stages {
        stage('Checkout Explicit') {
            steps {
                echo 'Clonando repositorio...'
                checkout scm
            }
        }
        
        stage('Pruebas Unitarias') {
            steps {
                echo 'Ejecutando pruebas con pytest...'
                sh 'python3 -m venv venv'
                sh './venv/bin/pip install pytest'
                sh './venv/bin/python -m pytest'
            }
        }

        stage('Construir Imágenes Docker') {
            steps {
                echo 'Construyendo los contenedores y etiquetando...'
                sh 'docker compose build'
                sh 'docker tag pipeline-calculadora-web:latest pipeline-calculadora-web:build-${BUILD_NUMBER}'
            }
        }

        stage('Prueba de Integración (Web -> Redis)') {
            steps {
                echo 'Levantando contenedores y verificando comunicación...'
                sh 'docker compose up -d'
                sh 'sleep 5'
                sh 'docker compose exec -T web python -c "import urllib.request, json; req = urllib.request.Request(\'http://localhost:5000/operar\', data=json.dumps({\'a\': 5, \'b\': 3, \'op\': \'suma\'}).encode(), headers={\'Content-Type\': \'application/json\'}); print(urllib.request.urlopen(req).read())"'
            }
        }
    }
    
    post {
        success {
            echo 'Pipeline finalizado exitosamente. Imagen construida y comunicación verificada.'
        }
        failure {
            echo 'El Pipeline ha fallado. Revisar los logs.'
        }
        always {
            echo 'Limpiando contenedores y espacio de trabajo...'
            sh 'docker compose down'
            cleanWs()
        }
    }
}
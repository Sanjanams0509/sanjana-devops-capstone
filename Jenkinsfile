pipeline {
    agent any

    environment {
        APP_PORT = '5001'
        DATA_DIR = '/tmp/hello-app-data'
        VENV_DIR = "${WORKSPACE}/.venv"
        PID_FILE = '/tmp/hello-app-5001.pid'
        LOG_FILE = '/tmp/hello-app-5001.log'
        JENKINS_NODE_COOKIE = 'dontKillMe'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Setup') {
            steps {
                sh '''
                    set -e
                    python3 -m venv "${VENV_DIR}"
                    "${VENV_DIR}/bin/pip" install --upgrade pip
                    "${VENV_DIR}/bin/pip" install -r requirements.txt pytest
                    mkdir -p "${DATA_DIR}"
                '''
            }
        }

        stage('Test') {
            steps {
                sh '''
                    set -e
                    "${VENV_DIR}/bin/pytest" -v
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    set -e
                    if [ -f "${PID_FILE}" ]; then
                        OLD_PID=$(cat "${PID_FILE}")
                        if kill -0 "${OLD_PID}" 2>/dev/null; then
                            kill "${OLD_PID}" || true
                            sleep 1
                        fi
                        rm -f "${PID_FILE}"
                    fi
                    pkill -f "flask --app app run.*--port ${APP_PORT}" || true

                    export DATA_DIR="${DATA_DIR}"
                    export FLASK_APP=app
                    nohup "${VENV_DIR}/bin/flask" --app app run --host 0.0.0.0 --port "${APP_PORT}" > "${LOG_FILE}" 2>&1 < /dev/null &
                    echo $! > "${PID_FILE}"
                '''
            }
        }

        stage('Verify') {
            steps {
                sh '''
                    set -e
                    for i in $(seq 1 15); do
                        if curl -fsS "http://127.0.0.1:${APP_PORT}/" > /tmp/app_response.txt; then
                            break
                        fi
                        sleep 1
                    done
                    curl -i "http://127.0.0.1:${APP_PORT}/"
                    echo "${BUILD_NUMBER}" > version.txt
                '''
                archiveArtifacts artifacts: 'app.py,requirements.txt,test_app.py,version.txt', fingerprint: true
            }
        }
    }
}

pipeline {
  agent { label 'python' }
  options { timestamps(); timeout(time: 10, unit: 'MINUTES') }
  stages {
    stage('Install & Test') {
      steps {
        container('python') {
          sh 'python3 --version && pip install -q --no-cache-dir -r requirements.txt && PYTHONPATH=src pytest -v'
        }
      }
    }
  }
}

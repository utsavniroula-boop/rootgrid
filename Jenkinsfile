
pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Verify website files') {
            steps {
                sh '''
                    set -eu
                    test -s index.html
                    test -s script.js
                    test -s style.css
                    echo "Website files verified."
                '''
            }
        }

        stage('Deploy to Nginx') {
            steps {
                sh '''
                    set -eu
                    install -m 664 index.html /srv/rootgrid-site/index.html
                    install -m 664 script.js /srv/rootgrid-site/script.js
                    install -m 664 style.css /srv/rootgrid-site/style.css
                    echo "RootGrid website deployed successfully."
                '''
            }
        }
    }
}

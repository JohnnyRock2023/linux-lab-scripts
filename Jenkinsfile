def notify(String status, String color) {
    def message = "${status}: ${env.JOB_NAME} #${env.BUILD_NUMBER}\n${env.BUILD_URL}"
    try {
        emailext(to: env.NOTIFY_EMAIL,
                 subject: "[Jenkins] ${status}: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                 body: message, attachLog: status != 'SUCCESS')
    } 
    catch (e) { 
        echo "Email failed: ${e.message}" 
    }
    try {
        slackSend(channel: env.SLACK_CHANNEL, color: color, message: message)
    } 
    catch (e) {
        echo "Slack failed: ${e.message}" 
    }
}

pipeline {
    agent any

    environment {
        PACKAGE_NAME = 'count-files'
        PACKAGE_VERSION = '2.0'
        PACKAGE_RELEASE = "${env.BUILD_NUMBER}"
        NOTIFY_EMAIL  = 'kutsenkoroma147@gmail.com'
	SLACK_CHANNEL = '#ci'
	GITHUB_REPO = 'JohnnyRock2023/linux-lab-scripts' 
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                sh 'ls -la'
            }
        }

	stage('Static Analysis') {
	    agent {
	        docker {
	            image 'koalaman/shellcheck-alpine:stable'
	            args '--entrypoint='
	            reuseNode true
	        }
	    }
	    steps {
	        sh 'shellcheck --severity=warning count_files.sh'
	    }
	}

        stage('Test Script') {
            steps {
                sh 'chmod +x count_files.sh'
                sh 'bash -n count_files.sh'
                sh './count_files.sh'
            }
        }
        
        stage('Build Packages') {
            failFast true 
	    parallel {
		stage('Build RPM') {
		    agent {
		        docker {
		            image 'fedora:latest'
		            args '-u root'
		            reuseNode true
		        }
		    }
		    steps {
		        sh '''
		            dnf install -y rpm-build rpmdevtools
		            rpmdev-setuptree
		            mkdir -p ~/rpmbuild/SOURCES/${PACKAGE_NAME}-${PACKAGE_VERSION}
		            cp count_files.sh ~/rpmbuild/SOURCES/${PACKAGE_NAME}-${PACKAGE_VERSION}/
		            cp count_files.conf ~/rpmbuild/SOURCES/${PACKAGE_NAME}-${PACKAGE_VERSION}/
		            cp count_files.1 ~/rpmbuild/SOURCES/${PACKAGE_NAME}-${PACKAGE_VERSION}/
		            cp LICENSE ~/rpmbuild/SOURCES/${PACKAGE_NAME}-${PACKAGE_VERSION}/
		            cd ~/rpmbuild/SOURCES
		            tar czvf ${PACKAGE_NAME}-${PACKAGE_VERSION}.tar.gz ${PACKAGE_NAME}-${PACKAGE_VERSION}
		            cp ${WORKSPACE}/packaging/rpm/count-files.spec ~/rpmbuild/SPECS/
		            rpmbuild -ba ~/rpmbuild/SPECS/count-files.spec
		            cp ~/rpmbuild/RPMS/noarch/*.rpm ${WORKSPACE}/
		        '''
		    }
		}

		stage('Build DEB') {
		    agent {
		        docker {
		            image 'ubuntu:latest'
		            args '-u root'
		            reuseNode true
		        }
		    }
		    steps {
		        sh '''
		            apt-get update
		            apt-get install -y build-essential debhelper devscripts
		            mkdir -p build/${PACKAGE_NAME}-${PACKAGE_VERSION}
		            cp count_files.sh build/${PACKAGE_NAME}-${PACKAGE_VERSION}/
		            cp count_files.conf build/${PACKAGE_NAME}-${PACKAGE_VERSION}/
		            cp count_files.1 build/${PACKAGE_NAME}-${PACKAGE_VERSION}/
		            cp LICENSE build/${PACKAGE_NAME}-${PACKAGE_VERSION}/
		            cp -r packaging/deb/debian build/${PACKAGE_NAME}-${PACKAGE_VERSION}/
		            cd build/${PACKAGE_NAME}-${PACKAGE_VERSION}
		            dpkg-buildpackage -us -uc -b
		            cp ../*.deb ${WORKSPACE}/
		        '''
		    }
		}
	    }
	}

        stage('Test RPM Installation') {
            agent {
                docker {
                    image 'oraclelinux:8'
                    args '-u root'
                    reuseNode true
                }
            }
            steps {
                sh '''
                    rpm -ivh ${PACKAGE_NAME}-*.rpm
                    count_files
                    rpm -e ${PACKAGE_NAME}
                '''
            }
        }

        stage('Test DEB Installation') {
            agent {
                docker {
                    image 'ubuntu:latest'
                    args '-u root'
                    reuseNode true
                }
            }
            steps {
                sh '''
                    dpkg -i ${PACKAGE_NAME}_*.deb || apt-get install -f -y
                    count_files
                    apt-get remove -y ${PACKAGE_NAME}
                '''
            }
        }
        stage('Publish Packages') {
	    steps {
		script {
		    def tag = "v${PACKAGE_VERSION}-${PACKAGE_RELEASE}"
		    def files = sh(script: 'ls *.rpm *.deb', returnStdout: true).trim().split('\n')

		    createGitHubRelease(
		        credentialId: 'github-token',
		        repository: env.GITHUB_REPO,
		        tag: tag,
		        commitish: env.GIT_COMMIT,
		        generateReleaseNotes: true
		    )

		    uploadGithubReleaseAsset(
		        credentialId: 'github-token',
		        repository: env.GITHUB_REPO,
		        tagName: tag,
		        uploadAssets: files.collect { [filePath: it] },
		        overwrite: true
		    )
		}
    	    }
	}
    }

    post {
        success {
            archiveArtifacts artifacts: '*.rpm,*.deb'
            notify('SUCCESS', 'good')
            echo 'Build completed successfully!'
        }
        failure {
            notify('FAILURE', 'danger')
            echo 'Build failed!'
        }
        cleanup {
            cleanWs()
        }
    }
}


pipeline {
    agent {
        label 'worker1'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout([
                    $class: 'GitSCM',
                    branches: [[name: '*/main']],
                    userRemoteConfigs: [[
                        url: 'https://github.com/umeshbr22/Devops_Nov.git',
                        credentialsId: 'github_token'
                    ]]
                ])
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Deploy to Artifactory') {
            steps {
                configFileProvider([
                    configFile(
                        fileId: 'b2801255-496d-4c8a-b363-89b9015404f3',
                        variable: 'MAVEN_SETTINGS'
                    )
                ]) {
                    sh 'mvn deploy -DskipTests -s "$MAVEN_SETTINGS"'
                }
            }
        }

        stage('Download Latest SNAPSHOT WAR and Deploy') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'jfrog_pass',
                        usernameVariable: 'ART_USER',
                        passwordVariable: 'ART_PASS'
                    )
                ]) {
                    script {

                        def baseUrl = 'http://16.176.136.82:8081/artifactory/libs-snapshot-local'
                        def groupPath = 'com/example/sample-webapp'
                        def artifactId = 'sample-webapp'
                        def version = '1.2-SNAPSHOT'

                        def metadataUrl = "${baseUrl}/${groupPath}/${version}/maven-metadata.xml"

                        withEnv([
                            "ART_BASE_URL=${baseUrl}",
                            "ART_GROUP_PATH=${groupPath}",
                            "ART_ARTIFACT_ID=${artifactId}",
                            "ART_VERSION=${version}",
                            "ART_METADATA_URL=${metadataUrl}"
                        ]) {

                            sh '''
                                set -eu

                                echo "Fetching Maven metadata from Artifactory..."

                                curl -fsSL \
                                    -u "$ART_USER:$ART_PASS" \
                                    "$ART_METADATA_URL" \
                                    -o metadata.xml

                                echo "Parsing Maven metadata..."

                                python3 - <<'PY' > snapshot-version.txt
import xml.etree.ElementTree as ET

root = ET.parse("metadata.xml").getroot()

snapshot_versions = root.findall(
    "./versioning/snapshotVersions/snapshotVersion"
)

war_versions = []

for entry in snapshot_versions:
    extension = entry.findtext("extension")
    classifier = entry.findtext("classifier")
    value = entry.findtext("value")

    if extension == "war" and not classifier and value:
        war_versions.append(value)

if not war_versions:
    raise SystemExit(
        "No unclassified WAR snapshot version found in Maven metadata"
    )

print(war_versions[-1])
PY

                                SNAPSHOT_VERSION=$(cat snapshot-version.txt)

                                WAR_NAME="${ART_ARTIFACT_ID}-${SNAPSHOT_VERSION}.war"

                                ARTIFACT_URL="${ART_BASE_URL}/${ART_GROUP_PATH}/${ART_VERSION}/${WAR_NAME}"

                                echo "WAR to download: $WAR_NAME"
                                echo "Downloading WAR from Artifactory..."

                                curl -fsSL \
                                    -u "$ART_USER:$ART_PASS" \
                                    -o "/tmp/$WAR_NAME" \
                                    "$ARTIFACT_URL"

                                test -s "/tmp/$WAR_NAME"

                                echo "Stopping Tomcat..."

                                sudo /opt/tomcat/tomcat-11/bin/shutdown.sh

                                echo "Removing old WAR and exploded application..."

                                sudo rm -f \
                                    "/opt/tomcat/tomcat-11/webapps/${ART_ARTIFACT_ID}.war"

                                sudo rm -rf \
                                    "/opt/tomcat/tomcat-11/webapps/${ART_ARTIFACT_ID}"

                                echo "Deploying new WAR to Tomcat..."

                                sudo cp \
                                    "/tmp/$WAR_NAME" \
                                    "/opt/tomcat/tomcat-11/webapps/${ART_ARTIFACT_ID}.war"

                                echo "Starting Tomcat..."

                                sudo /opt/tomcat/tomcat-11/bin/startup.sh

                                echo "Deployment commands completed: $WAR_NAME"
                            '''
                        }
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'Jenkins pipeline completed successfully!'
        }

        failure {
            echo 'Jenkins pipeline failed. Check the console output.'
        }
    }
}
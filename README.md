
# Deploying a Netflix Clone on AWS with DevSecOps practices Project

![AWS](https://custom-icon-badges.demolab.com/badge/AWS-%23FF9900.svg?logo=aws&logoColor=white&style=flat)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?logo=jenkins&logoColor=white&style=flat)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white&style=flat)
![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white&style=flat)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?logo=argo&logoColor=white&style=flat)
![Helm](https://img.shields.io/badge/Helm-0F1689?logo=helm&logoColor=white&style=flat)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white&style=flat)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white&style=flat)
![License](https://img.shields.io/badge/License-MIT-yellow)

This project is a showcase of a Netflix clone application deployed on **AWS**, built with a strong focus on **DevSecOps** principles. The goal is to create an automated and scalable deployment pipeline, integrating security and monitoring at every stage from code to production.

**Tech Stack:**

- Cloud platform using **AWS EC2** instances with **elastic ips**.
- Security Scanning using **SonarQube**, **Trivy**, and **OWASP Dependency-Check**.
- CI/CD Automation with **Jenkins**.
- Monitoring with **Prometheus** and **Grafana**.
- **GitOps** using **ArgoCD** and **Helm**.
- **Kubernetes** Orchestration using **EKS**.

<https://kubernetes.io/docs/home/>

<https://helm.sh/docs>

<https://argo-cd.readthedocs.io/en/stable/>

<https://www.eksworkshop.com/docs/automation/gitops/argocd/access_argocd>

<https://prometheus.io/docs/tutorials/getting_started/>

<https://computingforgeeks.com/argocd-eks-gitops-complete-guide/>

---

## Setup and Deployment

**Launch EC2**

- Provision an EC2 instance on AWS with Ubuntu 22.04.
- Connect to the instance using SSH.

**Clone the Code**

- Update all the packages and then clone the code.

```bash
    git clone https://github.com/houssemeddine-bouachiri/AWS-DevSecOps-project.git
```

**Install Docker**

```bash
    sudo apt-get update
    sudo apt-get install docker.io -y
    sudo usermod -aG docker $USER  
    newgrp docker
    sudo chmod 777 /var/run/docker.sock

    docker build -t netflix .
    docker run -d --name netflix -p 8081:80 netflix:latest

    #To delete
    docker stop <containerid>
    docker rmi -f netflix
```

**Get the API key for the app**

- Open a web browser and navigate to TMDB (The Movie Database) website.
- Login > Settings > API > Create > Submit
- Receive the TMDB API key

```bash
    docker build --build-arg TMDB_V3_API_KEY=<your-api-key> -t netflix .
```

**Install SonarQube and Trivy**

```bash
    docker run -d --name sonar -p 9000:9000 sonarqube:lts-community
        
    sudo apt-get install wget apt-transport-https gnupg lsb-release
    wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | sudo apt-key add -
    echo deb https://aquasecurity.github.io/trivy-repo/deb $(lsb_release -sc) main | sudo tee -a /etc/apt/sources.list.d/trivy.list
    sudo apt-get update
    sudo apt-get install trivy

    trivy image <imageid>
```

**Integrate SonarQube**

- Integrate SonarQube with your CI/CD pipeline.
- Configure SonarQube to analyze code for quality and security issues.

**Install Jenkins**

```bash
    #java
    sudo apt update
    sudo apt install fontconfig openjdk-17-jre
    java -version
    openjdk version "17.0.8" 2023-07-18
    OpenJDK Runtime Environment (build 17.0.8+7-Debian-1deb12u1)
    OpenJDK 64-Bit Server VM (build 17.0.8+7-Debian-1deb12u1, mixed mode, sharing)

    #jenkins
    sudo wget -O /usr/share/keyrings/jenkins-keyring.asc \
    https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
    echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
    https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
    /etc/apt/sources.list.d/jenkins.list > /dev/null
    sudo apt-get update
    sudo apt-get install jenkins
    sudo systemctl start jenkins
    sudo systemctl enable jenkins
```

- Access Jenkins in a web browser using the public IP of your EC2 instance : publicIp:8080

**Install Necessary Plugins in Jenkins**

- Manage Jenkins > Plugins > Available Plugins:
- SonarQube Scanner
- NodeJs Plugin
- Email Extension Plugin...

**Configure Java and Nodejs in Global Tool Configuration**

- Manage Jenkins > Tools > Install JDK(17) / NodeJs(16) > Apply/Save

**SonarQube**

- Create the token
- Jenkins Dashboard > Manage Jenkins > Credentials > Add Secret Text > Apply/Save

**Configure CI/CD Pipeline**

```groovy
    pipeline {
        agent any
        tools {
            jdk 'jdk17'
            nodejs 'node16'
        }
        environment {
            SCANNER_HOME = tool 'sonar-scanner'
        }
        stages {
            stage('clean workspace') {
                steps {
                    cleanWs()
                }
            }
            stage('Checkout Git') {
                steps {
                    git branch: 'main', url: 'https://github.com/houssemeddine-bouachiri/AWS-DevSecOps-project.git'
                }
            }
            stage("Sonarqube Analysis") {
                steps {
                    withSonarQubeEnv('sonar-server') {
                        sh '''$SCANNER_HOME/bin/sonar-scanner -Dsonar.projectName=Netflix \
                        -Dsonar.projectKey=<token-name>'''
                    }
                }
            }
            stage("quality gate") {
                steps {
                    script {
                        waitForQualityGate abortPipeline: false, credentialsId: 'Sonar-token'
                    }
                }
            }
            stage('Install Dependencies') {
                steps {
                    sh "npm install"
                }
            }
        }
    }
```

**Install Dependency-Check Plugin**

- Jenkins Dashboard > Manage Jenkins > Manage Plugins > Available > Type OWASP Dependency-Check > Install

**Configure Dependency-Check Tool**

- Dashboard > Manage Jenkins > Global Tool Configuration > OWASP Dependency-Check section > Add the tool's name > Save

**Install Docker Tools and Docker Plugins**

- Jenkins Dashboard > Manage Jenkins > Manage Plugins > Available > Type Docker
- Check the following Docker-related plugins:
  - Docker
  - Docker Commons
  - Docker Pipeline
  - Docker API
  - docker-build-step

**Add DockerHub Credentials**

- Dashboard > Manage Jenkins > Manage Credentials > System > Global credentials
- Click on "Add Credentials" on the left side
- Choose "Secret text" as the kind of credentials
- Enter your DockerHub credentials

**Complete Pipeline**

```groovy
    pipeline{
        agent any
        tools{
            jdk 'jdk17'
            nodejs 'node16'
        }
        environment {
            SCANNER_HOME=tool 'sonar-scanner'
        }
        stages {
            stage('clean workspace'){
                steps{
                    cleanWs()
                }
            }
            stage('Checkout Git'){
                steps{
                    git branch: 'main', url: 'https://github.com/houssemeddine-bouachiri/AWS-DevSecOps-project.git'
                }
            }
            stage("Sonarqube Analysis "){
                steps{
                    withSonarQubeEnv('sonar-server') {
                        sh '''$SCANNER_HOME/bin/sonar-scanner -Dsonar.projectName=Netflix \
                        -Dsonar.projectKey=<token-name>'''
                    }
                }
            }
            stage("quality gate"){
            steps {
                    script {
                        waitForQualityGate abortPipeline: false, credentialsId: 'Sonar-token' 
                    }
                } 
            }
            stage('Install Dependencies') {
                steps {
                    sh "npm install"
                }
            }
            stage('OWASP FS SCAN') {
                steps {
                    dependencyCheck additionalArguments: '--scan ./ --disableYarnAudit --disableNodeAudit', odcInstallation: 'DP-Check'
                    dependencyCheckPublisher pattern: '**/dependency-check-report.xml'
                }
            }
            stage('TRIVY FS SCAN') {
                steps {
                    sh "trivy fs . > trivyfs.txt"
                }
            }
            stage("Docker Build & Push"){
                steps{
                    script{
                    withDockerRegistry(credentialsId: 'docker', toolName: 'docker'){   
                        sh "docker build --build-arg TMDB_V3_API_KEY=<yourapikey> -t netflix ."
                        sh "docker tag netflix houssembo/netflix:latest"
                        sh "docker push houssembo/netflix:latest"
                        }
                    }
                }
            }
            stage("TRIVY"){
                steps{
                    sh "trivy image houssembo/netflix:latest > trivyimage.txt" 
                }
            }
            stage('Deploy to container'){
                steps{
                    sh 'docker run -d --name netflix -p 8081:80 houssembo/netflix:latest'
                }
            }
        }
    }

#If docker login fails
#sudo su
#sudo usermod -aG docker jenkins
#sudo systemctl restart jenkins
```

**Installing Prometheus**

```bash
    sudo useradd --system --no-create-home --shell /bin/false prometheus
    wget https://github.com/prometheus/prometheus/releases/download/v2.47.1/prometheus-2.47.1.linux-amd64.tar.gz

    tar -xvf prometheus-2.47.1.linux-amd64.tar.gz
    cd prometheus-2.47.1.linux-amd64/
    sudo mkdir -p /data /etc/prometheus
    sudo mv prometheus promtool /usr/local/bin/
    sudo mv consoles/ console_libraries/ /etc/prometheus/
    sudo mv prometheus.yml /etc/prometheus/prometheus.yml

    sudo chown -R prometheus:prometheus /etc/prometheus/ /data/

    sudo nano /etc/systemd/system/prometheus.service
```

Add the following content to the `prometheus.service` file:

```plaintext
    [Unit]
    Description=Prometheus
    Wants=network-online.target
    After=network-online.target

    StartLimitIntervalSec=500
    StartLimitBurst=5

    [Service]
    User=prometheus
    Group=prometheus
    Type=simple
    Restart=on-failure
    RestartSec=5s
    ExecStart=/usr/local/bin/prometheus \
        --config.file=/etc/prometheus/prometheus.yml \
        --storage.tsdb.path=/data \
        --web.console.templates=/etc/prometheus/consoles \
        --web.console.libraries=/etc/prometheus/console_libraries \
        --web.listen-address=0.0.0.0:9090 \
        --web.enable-lifecycle

    [Install]
    WantedBy=multi-user.target
```

Here's a brief explanation of the key parts in this `prometheus.service` file:

- `User` and `Group` specify the Linux user and group under which Prometheus will run.

- `ExecStart` is where you specify the Prometheus binary path, the location of the configuration file (`prometheus.yml`), the storage directory, and other settings.

- `web.listen-address` configures Prometheus to listen on all network interfaces on port 9090.

- `web.enable-lifecycle` allows for management of Prometheus through API calls.

```bash
    sudo systemctl enable prometheus
    sudo systemctl start prometheus
    sudo systemctl status prometheus
```

`http://<your-server-ip>:9090`

**Installing Node Exporter**

```bash
    sudo useradd --system --no-create-home --shell /bin/false node_exporter
    wget https://github.com/prometheus/node_exporter/releases/download/v1.6.1/node_exporter-1.6.1.linux-amd64.tar.gz

    tar -xvf node_exporter-1.6.1.linux-amd64.tar.gz
    sudo mv node_exporter-1.6.1.linux-amd64/node_exporter /usr/local/bin/
    rm -rf node_exporter*
```

Create a systemd unit configuration file for Node Exporter:

```bash
    sudo nano /etc/systemd/system/node_exporter.service
```

Add the following content to the `node_exporter.service` file:

```plaintext
    [Unit]
    Description=Node Exporter
    Wants=network-online.target
    After=network-online.target

    StartLimitIntervalSec=500
    StartLimitBurst=5

    [Service]
    User=node_exporter
    Group=node_exporter
    Type=simple
    Restart=on-failure
    RestartSec=5s
    ExecStart=/usr/local/bin/node_exporter --collector.logind

    [Install]
    WantedBy=multi-user.target
```

```bash
    sudo systemctl enable node_exporter
    sudo systemctl start node_exporter
    sudo systemctl status node_exporter
```

**Prometheus.yml**

- To configure Prometheus to scrape metrics from Node Exporter and Jenkins, you need to modify the `prometheus.yml` file. Here is an example `prometheus.yml` configuration:

```yaml
    global:
        scrape_interval: 15s

    scrape_configs:
        - job_name: 'node_exporter'
          static_configs:
            - targets: ["localhost:9100"]

        - job_name: 'jenkins'
          metrics_path: '/prometheus'
          static_configs:
            - targets: ["<your-jenkins-ip>:<your-jenkins-port>"]
```

Check the validity of the configuration file:

```bash
    promtool check config /etc/prometheus/prometheus.yml
```

Reload the Prometheus configuration without restarting:

```bash
    curl -X POST http://localhost:9090/-/reload
```

Access Prometheus targets at:

`http://<your-server-ip>:9090/targets`

**Installing Grafana**

```bash
    sudo apt-get update
    sudo apt-get install -y apt-transport-https software-properties-common

    wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -

    echo "deb https://packages.grafana.com/oss/deb stable main" | sudo tee -a /etc/apt/sources.list.d/grafana.list

    sudo apt-get update
    sudo apt-get -y install grafana

    sudo systemctl enable grafana-server
    sudo systemctl start grafana-server
    sudo systemctl status grafana-server
```

Access Grafana at:

`http://<your-server-ip>:3000`

**Add Prometheus Data Source**

- Data Sources > Prometheus
- In the "HTTP" section `http://<your-server-ip>:9090`
- Save & Test

**Import a Dashboard**

- Dashboards > Import dashboard > Code 1860 > Load > Prometheus data source > Import

**Add Prometheus Plugin**

- Add Prometheus metrics plugin to Jenkins
- Manage Jenkins > System > Prometheus

```yaml
    - job_name: 'jenkins'
      metrics_path: '/prometheus'
      static_configs:
        - targets: ["<your-jenkins-ip>:<your-jenkins-port>"]
```

**Implement Notification Services**

- Set up email notifications in Jenkins

## Creating Kubernetes Cluster on EKS

- EKS > Add cluster > Create > Input settings
- Compute > Add node group > Input settings

**Install Node Exporter using Helm**

```bash
    helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

    kubectl create namespace prometheus-node-exporter

    helm install prometheus-node-exporter prometheus-community/prometheus-node-exporter --namespace prometheus-node-exporter
```

`prometheus.yml file`

```yaml
    - job_name: 'Node'
      metrics_path: '/metrics'
      static_configs:
        - targets: ['nodeIp:9100']
```

**Install ArgoCD using Helm**

```bash
    helm repo add argo https://argoproj.github.io/argo-helm
    helm repo update argo
    helm install argocd argo/argo-cd -n argocd --create-namespace --wait
    kubectl -n argocd get all
    kubectl -n argocd patch svc argocd-server -p '{"spec":{"type":"LoadBalancer"}}'
    export ARGOCD_SERVER=$(kubectl get svc argocd-server -n argocd -o json | jq --raw-output '.status.loadBalancer.ingress[0].hostname')
    echo "https://$ARGOCD_SERVER"
    export ARGOCD_PWD=$(kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d)
    echo "$ARGOCD_PWD"
```

- Argo CD using the CLI

```bash
    kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
    argocd login $ARGOCD_SERVER --username admin --password $ARGOCD_PWD --insecure
```

**Set GitHub Repository**

- Settings > Repositories > Connect repo using https
- New App > Input settings
- `name`: Set the name for your application.
- `destination`: Define the destination where your application should be deployed.
- `project`: Specify the project the application belongs to.
- `source`: Set the source of your application, including the GitHub repository URL, revision, and the path to the application within the repository.
- `syncPolicy`: Configure the sync policy, including automatic syncing, pruning, and self-healing.

**Access the Application**

- To Access the app make sure port 30007 is open in the security group and then open a new tab and paste the NodeIP:30007, the app should be running.

**Cleanup**

- Terminate AWS EC2 instances/ Static Ips/ EKS...

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

**Star this repository if it helped you!**

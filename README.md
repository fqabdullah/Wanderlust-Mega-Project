# Wanderlust — Commands-Only README (with purpose per section)

A minimal, copy-paste friendly guide to bring up the MERN app on **AWS EKS** with **Jenkins CI**, **ArgoCD CD**, **SonarQube/Trivy** checks, and **Prometheus/Grafana** monitoring.

---

## 0) Master VM — Base Setup (installs Docker & Java runtime for Jenkins)
    sudo apt-get update
    sudo apt-get install -y docker.io
    sudo usermod -aG docker ubuntu && newgrp docker

## 1) Install Jenkins (CI server on Master)
    sudo apt update -y
    sudo apt install -y fontconfig openjdk-17-jre
    sudo wget -O /usr/share/keyrings/jenkins-keyring.asc https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
    echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" | \
      sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
    sudo apt-get update -y
    sudo apt-get install -y jenkins

## 2) AWS + Kubernetes CLIs (lets this host create/operate EKS)
### 2.1 AWS CLI
    curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
    sudo apt install -y unzip
    unzip awscliv2.zip
    sudo ./aws/install
    aws configure
### 2.2 kubectl
    curl -o kubectl https://amazon-eks.s3.us-west-2.amazonaws.com/1.19.6/2021-01-05/bin/linux/amd64/kubectl
    chmod +x ./kubectl
    sudo mv ./kubectl /usr/local/bin
    kubectl version --short --client
### 2.3 eksctl
    curl --silent --location \
      "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" \
      | tar xz -C /tmp
    sudo mv /tmp/eksctl /usr/local/bin
    eksctl version

## 3) Create EKS Cluster & Nodegroup (provisions Kubernetes control plane + workers)
    eksctl create cluster --name=wanderlust \
      --region=us-east-2 --version=1.30 --without-nodegroup
    eksctl utils associate-iam-oidc-provider --region us-east-2 --cluster wanderlust --approve
    eksctl create nodegroup --cluster=wanderlust --region=us-east-2 \
      --name=wanderlust --node-type=t2.large --nodes=2 --nodes-min=2 --nodes-max=2 \
      --node-volume-size=29 --ssh-access --ssh-public-key=eks-nodegroup-key

## 4) Jenkins Worker VM — Setup (runs builds, Docker, scanners)
### 4.1 Base packages & AWS CLI
    sudo apt update -y
    sudo apt install -y fontconfig openjdk-17-jre
    sudo su
    curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
    apt install -y unzip
    unzip awscliv2.zip
    sudo ./aws/install
    aws configure
    exit
### 4.2 SSH trust from Master (for JNLP/SSH agent)
    # on Master:
    ssh-keygen
    # copy public key to Worker -> ~/.ssh/authorized_keys
### 4.3 Docker on Worker (build/push images)
    sudo apt install -y docker.io
    sudo usermod -aG docker ubuntu && newgrp docker

## 5) CI Tools — SonarQube & Trivy (code quality & security scans)
### 5.1 SonarQube (Master, Docker container)
    docker run -itd --name SonarQube-Server -p 9000:9000 sonarqube:lts-community
### 5.2 Trivy (Worker, filesystem/image scanner)
    sudo apt-get install -y wget apt-transport-https gnupg lsb-release
    wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | sudo apt-key add -
    echo deb https://aquasecurity.github.io/trivy-repo/deb $(lsb_release -sc) main | \
      sudo tee -a /etc/apt/sources.list.d/trivy.list
    sudo apt-get update -y
    sudo apt-get install -y trivy

## 6) ArgoCD — GitOps CD on EKS (syncs deployments from Git to cluster)
### 6.1 Install ArgoCD to cluster
    kubectl create namespace argocd
    kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
    watch kubectl get pods -n argocd
    sudo curl --silent --location -o /usr/local/bin/argocd \
      https://github.com/argoproj/argo-cd/releases/download/v2.4.7/argocd-linux-amd64
    sudo chmod +x /usr/local/bin/argocd
### 6.2 Expose ArgoCD UI & get initial password
    kubectl get svc -n argocd
    kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "NodePort"}}'
    kubectl get svc -n argocd
    kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
### 6.3 Log in via CLI & register the cluster
    argocd login <ARGOCD_HOST:PORT> --username admin
    argocd cluster list
    kubectl config get-contexts
    argocd cluster add <KUBECONFIG_CONTEXT_NAME> --name wanderlust-eks-cluster

## 7) Docker Socket Permission (prevents build/push failures on Worker)
    sudo chmod 777 /var/run/docker.sock

## 8) Monitoring — Helm + kube-prometheus-stack (Prometheus/Grafana on EKS)
### 8.1 Install Helm
    curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
    chmod 700 get_helm.sh
    ./get_helm.sh
### 8.2 Add repos & install stack
    helm repo add stable https://charts.helm.sh/stable
    helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
    kubectl create namespace prometheus
    kubectl get ns
    helm install stable prometheus-community/kube-prometheus-stack -n prometheus
    kubectl get pods -n prometheus
    kubectl get svc -n prometheus
### 8.3 Expose Prometheus & Grafana (change Service type to NodePort)
    kubectl edit svc stable-kube-prometheus-sta-prometheus -n prometheus
    kubectl get svc -n prometheus
    kubectl edit svc stable-grafana -n prometheus
    kubectl get svc -n prometheus
### 8.4 Get Grafana admin password
    kubectl get secret --namespace prometheus stable-grafana -o jsonpath="{.data.admin-password}" | base64 --decode ; echo
    # Username: admin

## 9) Cleanup (deletes the entire EKS environment)
    eksctl delete cluster --name=wanderlust --region=us-west-1

---
**Notes**
- Replace placeholders like `<ARGOCD_HOST:PORT>` and `<KUBECONFIG_CONTEXT_NAME>` with your actual values.
- Ensure security group rules allow NodePorts you expose for ArgoCD/Grafana/Prometheus.

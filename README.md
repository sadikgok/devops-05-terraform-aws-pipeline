# DevOps Pipeline — Terraform & AWS CI/CD

Bu proje, **Next.js** tabanlı bir web uygulamasını uçtan uca otomatikleştiren bir DevOps pipeline örneğidir. Altyapı **Terraform** ile AWS üzerinde kurulur; **Jenkins** ile kod çekme, test, güvenlik taraması, Docker imajı oluşturma ve **Amazon EKS** üzerine dağıtım yapılır. İzleme katmanında **Prometheus** ve **Grafana** kullanılır.

## İçindekiler

- [Proje Mimarisi](#proje-mimarisi)
- [Kullanılan Teknolojiler](#kullanılan-teknolojiler)
- [Proje Yapısı](#proje-yapısı)
- [Ön Gereksinimler](#ön-gereksinimler)
- [AWS Kimlik Bilgileri](#aws-kimlik-bilgileri)
- [1. Makine: Jenkins Sunucusu](#1-makine-jenkins-sunucusu)
- [2. Makine: Monitoring Sunucusu](#2-makine-monitoring-sunucusu)
- [EKS Kurulumu ve Kubernetes Dağıtımı](#eks-kurulumu-ve-kubernetes-dağıtımı)
- [GitHub Webhook](#github-webhook)
- [Temizlik Komutları](#temizlik-komutları)

---

## Proje Mimarisi

```
GitHub (kod deposu)
    │
    ▼  webhook / SCM
Jenkins (CI/CD)
    ├── SonarQube  → kod kalitesi analizi
    ├── Trivy      → dosya sistemi güvenlik taraması
    ├── Docker Hub → imaj derleme ve push
    └── kubectl    → EKS'e deployment
            │
            ▼
    Amazon EKS (Kubernetes)
            │
            ▼
    Next.js uygulaması (port 3000)

Monitoring (ayrı EC2)
    ├── Prometheus  → metrik toplama
    ├── Node Exporter → sistem metrikleri
    └── Grafana     → görselleştirme
```

![DevOps Terraform Mimarisi](devops-terraform/DevOpsTerraform.jpg)

---

## DevOps için En Çok Kullanılan Teknolojiler

```
CI/CD:           Jenkins, Git, GitHub, GitOps, GitHub Actions, GitLab, GitLab CI, Bitbucket, Bamboo
Scripting:       Python, Bash, PowerShell
Containers:      Docker
Orchestration:   Kubernetes, Helm, ArgoCD
Cloud:           AWS, Azure, GCP
Virtualization:  VMware, VirtualBox
IaC:             Terraform, Ansible, CloudFormation
Monitoring:      Prometheus, Grafana, ELK
```

---

## Proje Yapısı

| Dosya / Klasör | Açıklama |
|---|---|
| `app/` | Next.js uygulama kaynak kodları |
| `Dockerfile` | Uygulama için Docker imaj tanımı |
| `Jenkinsfile` | Jenkins pipeline tanımı (build → scan → deploy) |
| `kubernetes/` | EKS deployment ve service manifestleri |
| `devops-terraform/01_JenkinsServer/` | Jenkins EC2 sunucusu Terraform modülü |
| `devops-terraform/02_MontitoringServer/` | Prometheus/Grafana EC2 sunucusu Terraform modülü |

### Jenkins Pipeline Aşamaları

1. **Clean Workspace** — çalışma alanını temizler
2. **SCM GitHub** — depodan kodu çeker
3. **Install Dependencies** — `npm install`
4. **SonarQube Scan** — statik kod analizi
5. **Trivy FS Scan** — dosya sistemi güvenlik taraması
6. **Docker Image Clean** — kullanılmayan imajları temizler
7. **Docker Build & Push** — imajı derler ve Docker Hub'a gönderir
8. **Deploy to Kubernetes** — EKS üzerinde pod ve service oluşturur

---

## Ön Gereksinimler

- AWS hesabı ve yönetici erişimi
- Terraform CLI
- AWS CLI
- SSH anahtarı (`My-Ubuntu-Key` adıyla AWS'de tanımlı olmalı)
- Docker Hub hesabı
- GitHub hesabı

### Yerel Geliştirme (Next.js)

Bu proje [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app) ile oluşturulmuş bir [Next.js](https://nextjs.org) uygulamasıdır.

```bash
npm run dev
```

Tarayıcıda: [http://localhost:3000](http://localhost:3000)

---

## AWS Kimlik Bilgileri

### IAM Kullanıcısı Oluşturma

1. AWS Konsolu → **IAM** → **Users** → `mydemouser` adında yeni kullanıcı oluştur
2. Kullanıcıya **Admin** yetkisi ver
3. **IAM → Users → mydemouser → Create access key** ile erişim anahtarı oluştur

```
Access key:        AAAAAAAAAAAAAAAAAAA
Secret access key: BBBBBBBBBBBBBBBBBBBBB
```

### AWS CLI Yapılandırması

Terminalde bir kez çalıştırmanız yeterlidir:

```bash
aws configure
```

```
AWS Access Key ID:     AAAAAAAAAAAAAAAAAAAAA
AWS Secret Access Key: BBBBBBBBBBBBBBBBBBBBB
Default region name:   us-east-1
Default output format: json
```

> Terraform tarafında `devops-terraform/01_JenkinsServer/01_provider.tf` dosyasına da aynı kimlik bilgileri girilir.

---

## 1. Makine: Jenkins Sunucusu

Terraform ile Jenkins sunucusu kurulur. Sunucu üzerinde Java, Docker, Jenkins, Trivy, Sonar Scanner, AWS CLI ve kubectl yüklüdür.

### Terraform ile Kurulum

```bash
cd devops-terraform/01_JenkinsServer
terraform init
terraform plan
terraform apply -auto-approve
```

### Sunucuda Yüklü Araçları Doğrulama

```bash
java --version
docker --version
jenkins --version
trivy --version
sonar-scanner --version
aws --version
kubectl version --client
sudo systemctl status jenkins --no-pager
```

### Docker Konteyner Yönetimi

```bash
docker ps -a
docker stop CONTAINER_ID
docker start CONTAINER_ID
docker ps -a
```

### Web Arayüzleri

Jenkins sunucusunun **PUBLIC_IP** adresini alın:

| Servis | URL |
|---|---|
| Jenkins | `http://PUBLIC_IP:8080` |
| SonarQube | `http://PUBLIC_IP:9000` |
| Next.js (geliştirme) | `http://PUBLIC_IP:3000` |

Jenkins ilk kurulum şifresi:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

### SonarQube Entegrasyonu

1. SonarQube arayüzüne gidin: `http://SONAR_PUBLIC_IP:9000/admin/users`
2. Jenkins için token oluşturun — örnek ad: `SonarTokenForJenkins`

```
squ_SSSSSSSSSSSSSSSSSSSSSSSSSSS
```

3. **SonarQubeQualityGates** quality gate tanımını yapılandırın
4. Webhook oluşturun: `http://JENKINS_PUBLIC_IP:8080/sonarqube-webhook`

### Docker Hub Entegrasyonu

1. Docker Hub'da token oluşturun — örnek ad: `MyDockerHubTokenForAWS`

```bash
docker login -u YOUR_USERNAME -p dckr_BBBBBBBBBBB
```

2. Jenkins'te **Credentials** bölümüne `dockerhub` kimliğiyle token'ı ekleyin

### Jenkins → Prometheus Plugin

Jenkins'e **Prometheus plugin** kurulur. Sistem metriklerinin Prometheus tarafından toplanması için plugin etkinleştirilir.

---

## 2. Makine: Monitoring Sunucusu

Prometheus, Node Exporter ve Grafana içeren ayrı bir EC2 sunucusu Terraform ile kurulur.

### Kurulum Öncesi: Sürüm Güncelleme

`devops-terraform/02_MontitoringServer/03_install.sh` dosyasındaki Prometheus ve Node Exporter sürümlerini güncel sürümlerle eşleştirin:

- [Prometheus releases](https://github.com/prometheus/prometheus/releases/)
- [Node Exporter releases](https://github.com/prometheus/node_exporter/releases)

### Terraform ile Kurulum

```bash
cd devops-terraform/02_MontitoringServer
terraform init
terraform plan
terraform apply -auto-approve
```

Kurulum sonrası sunucuya **Elastic IP** atanır.

### SSH ile Bağlantı ve Servis Kontrolü

MobaXterm veya benzeri bir SSH istemcisiyle sunucuya bağlanın:

```bash
sudo systemctl status prometheus    # Ctrl+C ile çık
sudo systemctl status node_exporter # Ctrl+C ile çık
sudo systemctl status grafana-server # Ctrl+C ile çık
```

### Prometheus

Tarayıcıda: `http://MONITORING_PUBLIC_IP:9090`

**Node Exporter takip kaydı eklemek için** `/etc/prometheus/prometheus.yml` dosyasını düzenleyin:

```bash
cd /etc/prometheus
sudo nano prometheus.yml
```

```yaml
- job_name: "node_exporter"
  static_configs:
    - targets: ["MONITORING_PUBLIC_IP:9100"]
```

Değişiklikleri uygulamak için:

```bash
promtool check config /etc/prometheus/prometheus.yml
curl -X POST http://localhost:9090/-/reload
```

### Grafana

Tarayıcıda: `http://MONITORING_PUBLIC_IP:3000`

1. Veri kaynağı (Data Source) olarak Prometheus ekleyin
2. URL: `http://MONITORING_PUBLIC_IP:9090`

**Jenkins metriklerini takip etmek için** `prometheus.yml` dosyasına:

```yaml
- job_name: "jenkins"
  metrics_path: "/prometheus"
  static_configs:
    - targets: ["JENKINS_PUBLIC_IP:8080"]
```

Değişiklikleri uygulamak için:

```bash
promtool check config /etc/prometheus/prometheus.yml
curl -X POST http://localhost:9090/-/reload
```

Önerilen Grafana dashboard: [Jenkins Performance and Health Overview (ID: 9964)](https://grafana.com/grafana/dashboards/9964-jenkins-performance-and-health-overview/)

### Jenkins E-posta Bildirimleri (Gmail)

Jenkins pipeline sonuçlarını e-posta ile almak için Gmail **App Passwords** kullanılır:

```
E-posta: YOUR_MAIL_ID@gmail.com
Token: aaaa bbbb cccc dddd
```

### Docker Dangling İmaj Temizliği

Kullanılmayan imajlar disk alanını doldurabilir. Periyodik temizlik:

```bash
docker image prune -f
```

Detay: [Docker image prune dokümantasyonu](https://docs.docker.com/reference/cli/docker/image/prune/)

---

## EKS Kurulumu ve Kubernetes Dağıtımı

Jenkins sunucusunda EKS kümesi oluşturulur ve uygulama Kubernetes'e dağıtılır.

### Gerekli Araçların Kurulumu (Jenkins EC2)

```bash
sudo apt update
sudo apt upgrade -y
```

**AWS CLI v2:**

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
sudo apt install unzip
unzip awscliv2.zip
sudo ./aws/install
aws --version
```

**kubectl:**

```bash
sudo apt install curl
curl -LO https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
kubectl version --client
```

**eksctl:**

```bash
curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
cd /tmp
sudo mv /tmp/eksctl /bin
eksctl version
```

### EC2 Instance Role

Jenkins EC2 makinesine **AdministratorAccess** IAM rolü (`EKS_EC2_ROLE`) eklenmelidir. Bu rol, EKS kümesi oluşturma ve yönetme yetkisi sağlar.

> CPU kotası nedeniyle node'lar `us-west-2` bölgesinde oluşturulur.

### EKS Kümesi Oluşturma

```bash
eksctl create cluster --name my-workspace \
  --region us-west-2 \
  --node-type t3.xlarge \
  --nodes 2
```

### Kubernetes Komutları

```bash
kubectl config view
kubectl get service
kubectl get svc
kubectl get svc --all-namespaces
kubectl get service -o wide
kubectl get nodes -o wide
kubectl get pods -o wide
```

### Helm ile Prometheus Stack (EKS içi)

**Helm kurulumu (snap):**

```bash
sudo snap install helm --classic
helm version
```

**Alternatif kurulum:**

```bash
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/master/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh
helm version
```

**Prometheus stack kurulumu:**

```bash
helm repo add stable https://charts.helm.sh/stable
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
kubectl create namespace prometheus
helm install stable prometheus-community/kube-prometheus-stack -n prometheus
kubectl get pods -n prometheus
```

Prometheus servisini dışarıya açmak için:

```bash
kubectl edit svc stable-kube-prometheus-sta-prometheus -n prometheus
```

Şu alanları güncelleyin:

```yaml
targetPort: 9090
type: LoadBalancer
```

```bash
kubectl get svc -n prometheus
```

Tüm kurulumlar tamamlandıktan sonra:

```bash
sudo reboot
```

---

## GitHub Webhook

GitHub'a commit atıldığında Jenkins pipeline'ının otomatik tetiklenmesi için webhook tanımlanır:

**GitHub → Repository Settings → Webhooks → Add webhook**

Örnek webhook URL'si:

```
https://github.com/mimaraslan/devops-05-terraform-aws-pipeline/settings/hooks
```

---

## Temizlik Komutları

### EKS Kaynaklarını Silme

**Sadece deployment:**

```bash
kubectl delete deployment.apps/my-workspace
```

**Sadece service:**

```bash
kubectl delete service/my-workspace-service
```

**Prometheus namespace:**

```bash
kubectl delete --all pods -n prometheus
kubectl delete namespace prometheus
```

**Tüm EKS kümesi ve ilişkili AWS kaynakları:**

```bash
export AWS_DEFAULT_REGION=us-west-2
eksctl delete cluster --name my-workspace
```

### Terraform Kaynaklarını Silme

Terraform'un yönettiği EC2, güvenlik grubu ve diğer kaynakları silmek için ilgili modül dizininde:

```bash
terraform destroy
```

---

## Özet

Bu proje şu akışı uçtan uca gösterir:

1. **Terraform** → AWS'de Jenkins ve Monitoring sunucularını kurar
2. **Jenkins** → GitHub'dan kodu alır, analiz eder, Docker imajı üretir
3. **EKS** → İmaj Kubernetes'e dağıtılır, uygulama yük dengeleyici üzerinden erişilebilir hale gelir
4. **Prometheus + Grafana** → Pipeline ve altyapı metrikleri izlenir

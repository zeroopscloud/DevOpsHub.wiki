### * Welcome to the DevOpsHub wiki! 

📌 Contributor Preparation – Before Next Scrum Sync
Objective

All contributors are expected to complete the following foundational preparations before the next project meeting.
This ensures everyone can collaborate effectively and move faster during implementation.

# 🐧 Linux

*  Understand Linux fundamentals and terminal usage
*  Practice basic commands:
*  File and directory navigation
*  Viewing and editing files
*  Permissions and ownership (high-level)
*  Become comfortable working in a CLI environment

# 🌱 Git

* Understand version control concepts:
* Repository, commit, branch, merge
* Practice basic workflows:
* Clone, add, commit, push, pull
* Basic conflict awareness

# 🧩 GitHub

* Create and manage repositories
* Push code and pull changes
* Understand pull requests and reviews
* Navigate issues and project boards

# ☁️ Cloud Account Creation (Overview Only)

* Create an account on at least one cloud provider
* (Preferred: AWS; Azure or GCP acceptable)
* Explore the cloud console UI:
* Dashboard and service navigation
* Regions and account settings
* High-level view of compute, storage, IAM, and networking
* No deep configuration required

AWS Account Creds: 

Sing in Using Root User : sms9356307015@gmail.com
              Passoword : Dad@1432

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>DevOpsHub – AWS Free‑Tier CI/CD Setup (MVP)</h1><p>This wiki documents <strong>exactly what was done</strong>, <strong>why it was done</strong>, <strong>issues faced</strong>, and <strong>how they were resolved</strong> while building the <strong>DevOpsHub MVP</strong>.</p><p>The goal of this setup is:</p><ul><li><p>✅ 100% AWS <strong>Free Tier</strong></p></li><li><p>✅ <strong>No local installations</strong> (works from any machine)</p></li><li><p>✅ Production‑grade <strong>IAM best practices</strong></p></li><li><p>✅ Real <strong>CI/CD pipeline</strong> suitable for a startup MVP</p></li></ul><hr><h2>1. Project Overview</h2><p><strong>Project Name:</strong> DevOpsHub<br><strong>Repository:</strong> <a href="https://github.com/zeroopscloud/DevOpsHub">https://github.com/zeroopscloud/DevOpsHub</a></p><p><strong>Type:</strong> Static website (HTML/CSS/Assets)</p><p><strong>Initial Hosting:</strong> GitHub Pages<br><strong>Target Hosting:</strong> AWS S3 (Static Website Hosting)</p><p><strong>Why AWS S3?</strong></p><ul><li><p>Multi‑AZ by default</p></li><li><p>Highly available</p></li><li><p>Free Tier eligible</p></li><li><p>Perfect for static MVPs</p></li></ul><hr><h2>2. Final Architecture (What We Built)</h2><pre><code>GitHub Repository (DevOpsHub)
        ↓
Jenkins (EC2 – Free Tier)
        ↓
Docker (Build consistency)
        ↓
AWS S3 (Static Website, Multi‑AZ)
</code></pre><p><strong>Key Principles:</strong></p><ul><li><p>No secrets stored on servers</p></li><li><p>IAM Role‑based access</p></li><li><p>Automated deployments</p></li></ul><hr><h2>3. Repository Structure (Confirmed)</h2><pre><code>DevOpsHub/
├── .github/
├── assets/
├── scripts/
├── Study Documents Daily Updates/
├── index.html
├── README.md
├── rss.xml
├── sitemap.xml
</code></pre><p>✅ <code inline="">index.html</code> at root → perfect for S3 static hosting<br>✅ Assets separated cleanly<br>✅ SEO files included</p><hr><h2>4. AWS Services Used (Free Tier Only)
<img width="477" height="221" alt="image" src="https://github.com/user-attachments/assets/09cc5e56-a279-4c34-bce9-2bb38880dfa3" /></h2>
Service | Purpose | Cost
-- | -- | --
S3 | Static website hosting | $0
EC2 (t2.micro) | Jenkins server | $0
IAM | Access control | $0
CloudWatch | Logs/metrics | $0 



<hr><h2>5. S3 Static Website Setup</h2><h3>5.1 Bucket Creation</h3><ul><li><p>Created S3 bucket with a <strong>globally unique name</strong></p></li><li><p>Enabled <strong>Static Website Hosting</strong></p></li></ul><p>Settings:</p><ul><li><p>Index document: <code inline="">index.html</code></p></li><li><p>Error document: <code inline="">index.html</code></p></li></ul><h3>5.2 Why S3 Works for MVP</h3><ul><li><p>Multi‑AZ automatically</p></li><li><p>No server management</p></li><li><p>Scales instantly</p></li></ul><hr><h2>6. IAM Strategy (Very Important)</h2><h3>6.1 IAM Users (Humans)</h3><p>Created <strong>two IAM users</strong> for team collaboration:</p><ul><li><p><code inline="">dev-team-user1</code></p></li><li><p><code inline="">dev-team-user2</code></p></li></ul><p>Purpose:</p><ul><li><p>Human access</p></li><li><p>Optional CLI usage on personal machines</p></li></ul><p>Attached <strong>least‑privilege S3 policy</strong>:</p><pre><code class="language-json">{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket",
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject"
      ],
      "Resource": [
        "arn:aws:s3:::devopshub-unique-2026",
        "arn:aws:s3:::devopshub-unique-2026/*"
      ]
    }
  ]
}
</code></pre><hr><h3>6.2 IAM Role (AWS Services – Best Practice)</h3><p>Created IAM Role:</p><ul><li><p><strong>Name:</strong> <code inline="">DevOpsHub-EC2-Role</code></p></li><li><p><strong>Trusted Entity:</strong> EC2</p></li></ul><p>Attached policies:</p><ul><li><p><code inline="">AmazonS3ReadOnlyAccess</code> (initial testing)</p></li><li><p>(Later can be replaced with scoped write policy)</p></li></ul><p>Attached this role to the Jenkins EC2 instance.</p><p>✅ <strong>Rule followed:</strong></p><blockquote><p>IAM Users = Humans<br>IAM Roles = AWS Services</p></blockquote><hr><h2>7. Jenkins Setup (Cloud‑Only)</h2><h3>7.1 EC2 Instance</h3><ul><li><p>Amazon Linux 2</p></li><li><p>Instance type: <code inline="">t2.micro</code> (Free Tier)</p></li></ul><h3>7.2 Jenkins Installation</h3><pre><code class="language-bash">sudo yum update -y
sudo yum install java-11-openjdk-devel -y
sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo
sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io.key
sudo yum install jenkins -y
sudo systemctl start jenkins
sudo systemctl enable jenkins
</code></pre><p>Access Jenkins via:</p><pre><code>http://&lt;EC2-PUBLIC-IP&gt;:8080
</code></pre><hr><h2>8. Docker Integration</h2><h3>8.1 Jenkins User Shell Issue</h3><p><strong>Problem:</strong><br>Docker commands failed for Jenkins user.</p><p><strong>Root Cause:</strong><br>Jenkins user had <code inline="">/sbin/nologin</code> shell.</p><p><strong>Fix:</strong></p><pre><code class="language-bash">sudo usermod -s /bin/bash jenkins
sudo su - jenkins
docker ps
</code></pre><p>Docker access confirmed.</p><hr><h2>9. Dockerfile (Added to Repo)</h2><pre><code class="language-Dockerfile">FROM nginx:alpine
COPY . /usr/share/nginx/html
</code></pre><p>Purpose:</p><ul><li><p>Build consistency</p></li><li><p>DevOps best practice</p></li><li><p>Interview‑ready setup</p></li></ul><hr><h2>10. Jenkinsfile (CI/CD Pipeline)</h2><pre><code class="language-groovy">pipeline {
    agent any

    environment {
        BUCKET = "devopshub-unique-2026"
        AWS_DEFAULT_REGION = "us-east-1"
    }

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com/zeroopscloud/DevOpsHub.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t devopshub-site .'
            }
        }

        stage('Deploy to S3') {
            steps {
                sh '''
                aws s3 sync . s3://$BUCKET \
                --exclude ".git/*" \
                --exclude ".github/*" \
                --exclude "Jenkinsfile" \
                --exclude "Dockerfile" \
                --exclude "README.md"
                '''
            }
        }
    }
}
</code></pre><hr><h2>11. Major Issue Faced &amp; Resolution (Critical Learning)</h2><h3>Issue: <code inline="">AccessDenied</code> for S3</h3><p>Error:</p><pre><code>User arn:aws:iam::xxxx:user/dev-team-user1 is not authorized
</code></pre><h3>Root Cause</h3><ul><li><p><code inline="">aws configure</code> was run earlier</p></li><li><p>Static IAM user credentials existed in <code inline="">~/.aws</code></p></li><li><p>AWS CLI credential priority caused <strong>IAM User to override IAM Role</strong></p></li></ul><h3>Fix</h3><pre><code class="language-bash">rm -rf ~/.aws
aws sts get-caller-identity
</code></pre><p>Expected output:</p><pre><code>arn:aws:sts::&lt;account-id&gt;:assumed-role/DevOpsHub-EC2-Role/i-xxxx
</code></pre><h3>Key DevOps Lesson</h3><ul><li><p>❌ Never store access keys on servers</p></li><li><p>✅ Always use IAM Roles for EC2</p></li></ul><hr><h2>12. Current Status</h2><ul><li><p>✅ AWS S3 static hosting ready</p></li><li><p>✅ Jenkins CI/CD operational</p></li><li><p>✅ IAM best practices followed</p></li><li><p>✅ Fully cloud‑based workflow</p></li><li><p>✅ $0 cost (Free Tier)</p></li></ul><hr><h2>13. Why This Is Startup‑Ready MVP</h2><ul><li><p>Secure by design</p></li><li><p>Zero infra overhead</p></li><li><p>Easy to onboard contributors</p></li><li><p>Scales without redesign</p></li><li><p>Investor &amp; customer demo ready</p></li></ul><hr><h2>14. Next Planned Enhancements</h2><ul><li><p>Jenkins webhook (auto deploy on push)</p></li><li><p>Terraform for full IaC</p></li><li><p>Custom domain via Cloudflare (free)</p></li><li><p>GitHub Actions (OIDC → AWS)</p></li></ul><hr><h2>15. Summary</h2><p>This MVP demonstrates <strong>real‑world DevOps</strong>, not tutorials:</p><ul><li><p>IAM Roles</p></li><li><p>CI/CD</p></li><li><p>Cloud‑only operations</p></li><li><p>Security‑first mindset</p></li></ul><p>This setup will be used as the <strong>foundation for DevOpsHub as a startup platform</strong>.</p></body></html><!--EndFragment-->
</body>
</html>

# ⏳ Timeline

_**✔ All the above preparations must be completed before the next scrum meeting.**_  





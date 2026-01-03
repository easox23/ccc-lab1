# Lab 1: Introduction to AWS and Infrastructure as Code


## 1. Overview and Objectives

This lab introduces you to fundamental AWS concepts and infrastructure-as-code practices. You will build a Virtual Private Cloud (VPC) with a public subnet, launch an EC2 instance, configure a web server inside the EC2, establish a VPC peering connection and monitor your infrastructure using CloudWatch. Finally, you'll recreate your infrastructure using Terraform to learn infrastructure-as-code principles.

**Team Structure:**
- Work in teams of 2
- You will need to find a partner team for part 6b (VPC Peering)

**Learning Objectives:**
- Understand VPC networking fundamentals (subnets, internet gateways, route tables)
- Launch and configure EC2 instances
- Configure security groups for network access control
- Establish VPC peering connections between AWS accounts
- Monitor EC2 instances using CloudWatch
- Implement infrastructure-as-code using Terraform

## 2. Prerequisites

Before starting this lab, ensure you have the following installed and configured:

- **GitHub Account with SSH Authentication**
- **WSL (Windows only)**: If you're on Windows, install Windows Subsystem for Linux (WSL) and use a Linux distribution (Ubuntu recommended)
- **Git**: Install Git and configure it with your name and email
- **Docker Desktop**
- **Terraform**: Install Terraform (version 1.14 or later)
- **Visual Studio Code**: Install VS Code with recommended extensions:
  - Git Graph

## 3. Introduction

This lab is divided into two main parts:

**Part 1: Manual Configuration**
You will manually configure AWS resources through the AWS Console to understand the underlying concepts:
1. VPCs in AWS
2. EC2 instance and public connectivity
3. Nginx web servers
4. VPC peering and private connectivity
5. Monitoring of Cloud resources

**Part 2: Infrastructure as Code**
You will recreate your infrastructure from the previous steps using Terraform.

The architecture diagram below shows the final network and instance layout used in this lab:

![Final Architecture](img/final-architecture.png)


## 4. Accesing your AWS account

TODO:
To access an AWS account (our Cloud provider for the course), we will use AWS Academy. This provides real AWS accounts, with some limitations on service and role usage to control spend.

## Part 1: Manual Configuration

### 1. Configuring your VPC

Now that we have access to our AWS account, we will create a VPC with a public subnet and internet gateway.
#### 1.1 - Go to the VPC service

Open the AWS Management Console and search for "VPC". Select the VPC service to start configuring your network resources.

![1.1 - Go to the VPC service](img/1.1-go-to-vpc-service.png)

#### 1.2 - In the VPC service, go to your VPCs

From the VPC dashboard, click **VPCs** (or the "VPCs" link) to view existing VPCs in the account and region. This view lists VPC IDs, CIDR blocks, and tenancy settings which you'll confirm before creating a new VPC.

![1.2 - In the VPC service, go to your VPCs](img/1.2-your-vpcs.png)

#### 1.3 - Click on Create VPC

Click the **Create VPC** button to begin the VPC creation wizard. The wizard guides you through naming the VPC, choosing an IPv4 CIDR block, and optionally creating subnets and gateways.
Us
![1.3 - Click on create VPC](img/1.3-create-vpc.png)

#### 1.4 - Create a VPC with the following settings

In the creation form provide the basic settings for this lab. Typical values used in the lab are:

- **Name tag**: Choose a name appropriate for your team
- **IPv4 CIDR block**: Choose a /24 CIDR, and ensure this does not overlap with your partner's VPC!
- **IPv6 CIDR block**: None (IPv6 adoption is growing, but IPv4 is still the main system.)
- **Tenancy**: Default (only customers that have strict physical isolation requirements change this)
- **Number of AZs**: 1 (note that typically for high availability you would choose at least 2)
- **Number of Public Subnets**: 1 (will be used for an EC2 with public IPs)
- **Number of Private Subnets**: 0 (for this lab we won´t be using them. However, for security reasons EC2s would typically go in private subnets.)
- **NAT GWs**: None (since the EC2 will have a public IP, there is no need for NAT)

![1.4 - Create a VPC with the following settings](img/1.4-create-vpc-settings.png)

#### 1.5 - Verify resource creation

Confirm the VPC and its associated resources were created successfully. Inspect and document in your lab report the 4 resources this created. 

![1.5 - Verify resource creation](img/1.5-verify-resource-creation.png)


### 2. Launch Your EC2

In this section, you will launch an EC2 instance in your public subnet and configure a web server.

#### 2.1 - Go to instances in EC2 service

From the AWS console, go to the EC2 service and to the instances tab.

![2.1 - Go to instances in EC2 service](img/2.1-go-to-instances-ec2-service.png)

#### 2.2 - Click on Launch instances

From there, click the **Launch instances** button. This begins the instance creation wizard where you will select an Amazon Machine Image (AMI), configure the instance type, networking, storage, and other settings.

![2.2 - Click on Launch instances](img/2.2-click-on-launch-instances.png)

#### 2.3 - Configure the instance

We will use the following configuration for the instance:
1. **Name**: appropriate name for your team's VM
2. **AMI**: Amazon Linux 2023 kernel-6.1 AMI ( the blueprint for creating the VM, contains info around preinstalled software, OS and other configurations)
3. **Instance Type**: t3.micro (defines the size of the VM in terms of CPUs, RAM and Network access)
4. **Key pair**: vockey (authorizes your labs SSH key to connect to the EC2)

![2.3 - Configure the instance image and size](img/2.3-configure-instance-image-and-size.png)

#### 2.4 - Configure networking settings

Select your VPC and public subnet created in Section 1. Enable **Auto-assign Public IP** so the instance receives a public IPv4 address for internet access. Select create a new security group, and add inbound rules to allow HTTP (port 80) and ICMP traffic from appropriate sources.

![2.4 - Configure networking settings](img/2.4-configure-networking-settings.png)

#### 2.5 - Configure storage and credentials

Configure the root volume size of your EC2 instance to have 20GiB of disk.
We will also add the LabInstanceProfile to the IAM instance profile setting. This authorizes the EC2 instance to use Sessions Manager so that we can connect to it. You can read about how Sessions Manager works compared to SSH [here](https://dev.to/afiqiqmal/aws-session-manager-vs-ssh-n3f)

![2.5 - Configure storage and credentials](img/2.5-configure-storage-and-credentials.png)

#### 2.6 - Launch the instance

Review the instance launch summary. Click **Launch** to create and start the instance.

![2.6 - Launch the instance](img/2.6-launch-the-instance.png)

#### 2.7 - View instance details and click on Connect

Wait for the instance to enter "Running" state. Select the instance from the Instances list, then click the **Connect** button to open connection options for accessing the instance.

![2.7 - View instance details and click on Connect](img/2.7-view-instance-details-and-click-on-connect.png)

#### 2.8 - Connect using Session Manager

In the Connect dialog, select the **Session Manager** tab. Click **Connect** to open a browser-based terminal session with shell access to your instance. Session Manager requires no SSH keys and simplifies secure access.



![2.8a - Connect using Session Manager](img/2.8-connect-using-session-manager.png)

After clicking Connect, a new browser tab or window opens with a terminal interface. You now have command-line access to your EC2 instance and can run commands to configure the web server.

![2.8b - You should see a terminal with access to your EC2 instance](img/2.8a-terminal-access-to-ec2-instance.png)

#### 2.9 - Run the commands from bootstrap-nginx.sh to configure your nginx web server on the EC2

Use the script found in `scripts/bootstrap-nginx.sh`. Copy and paste its contents in the Terminal. This will:
1. Updates all installed system packages to the latest available versions and applies security patches.
2. Installs the NGINX web server and any required dependencies from the system repositories.
3. Starts the NGINX service so it begins accepting HTTP requests immediately.
4. Configures NGINX to automatically start on every system boot.
5. Creates a basic HTML file that will be served as the default web page by the web server.
6. Places the HTML file in the standard NGINX document root so it is accessible via a browser.
7. Restarts the NGINX service to ensure the newly created web page is loaded and served.
8. Checks the current status of the NGINX service to confirm it is running successfully.

![2.9a - Run the commands from bootstrap-nginx.sh to configure your nginx web server on the EC2](img/2.9-run-bootstrap-nginx-commands.png)

After running the bootstrap script, nginx should be running and accessible. Check that you get a succesful message like the one seen below.

![2.9b - Successful Nginx configuration](img/2.9a-successful-nginx-configuration.png)

#### 2.10 - Query localhost to check that the web server is working

From the EC2 terminal, run `curl http://localhost` to verify that nginx is serving content correctly. You should see the HTML welcome page returned, confirming the web server is operational and ready for public access.

![2.10 - Query localhost to check that the web server is working](img/2.10-query-localhost-web-server.png)


### 3. Reach Your Web Server

#### Step 3a: Access via Public IP


2. **Open the web server in a browser**
   - In a local browser, open `http://<your-public-ip>` (replace `<your-public-ip>` with the public IP of your EC2 instance).
   - This should show the simple NGINX welcome page created by the bootstrap script.
   - ![Open web server in browser](img/3a.3-ping-web-server.png)

3. **Verify from the instance**
   - From your own computer, run:
     - `curl http://<your-public-ip>` — ensures the public IP responds from the instance
     ![Curl your web server](img/3a.2-curl-web-server.png)
     - You can also `ping <your-public-ip>` to check basic network reachability.
     ![Ping web server from instance](img/3a.3-ping-web-server.png)

> Note: If the browser cannot reach the site, ensure the instance's security group allows inbound HTTP and ICMP from your source address (e.g., 0.0.0.0/0 for public access in this lab).

#### Step 3b: Create a VPC Peering Connection with Partner Team

If we use public IPs, our traffic is going through the public internet. This has a whole suite of problems:
  - Since we are sending unencrypted traffic (HTTP communication) anyone can read it.
  - Anyone can probe our webserver and look for vulnerabilities.
  - Attackers can overload our web server with distributed denial of service attacks (DDoS)

We can use VPC peering to create a private network connection that relies on AWS networking backbone to communicate EC2 instances. 

1. **Identify your VPC CIDR**
   - In the VPC Console, select `VPCs` and note your VPC's **IPv4 CIDR block** (you will need to share this with your partner).
   - ![Identify VPC CIDR](img/3b.1-identify-vpc-cidr.png)

For the next steps, one team will be the requester team, and the other the accepter:

2. **Requester Team: Create the peering connection**
   - Navigate to `Peering Connections` → `Create peering connection`.
   - Set **Name**: `lab1-peer-to-partner`.
   - **VPC (Requester)**: Select your VPC.
   - **Account**: Choose `Another account` and enter your partner's AWS Account ID.
   - **VPC (Accepter)**: Enter your partner's VPC ID.
   - Click **Create peering connection** and copy the peering connection ID for your partner.
   - ![Create peering connection](img/3b.2-create-peering-connection)

3. **Accepter Team: Accept the pending peering connection**
   - Your partner will create the request; once they do, the accepter should go to `Peering Connections`, find the pending request, select it and choose **Actions → Accept request**.
   - ![Accept peering request](img/3b.4-accept-peering.png)

4. **Identify the route table used by your EC2 instance**
   - In the VPC Console go to `Route Tables` and find the route table associated with your public subnet.
   - ![Identify route table](img/3b.5-identify-route-table.png)

5. **Add a route to your partner's VPC** (both teams must do this)
   - In the identified route table
   - Add a route with:
     - **Destination**: Partner's VPC CIDR.
     - **Target**: The VPC peering connection that you just created (pcx-...)
   - Save changes.
   - Repeat the same on your partner's route table pointing to your VPC CIDR.
   - ![Add route to peering connection](img/3b.6-add-route.png)

6. **Test connectivity across the peering connection**
   - From your EC2 instance (Session Manager shell), try:
     - `ping <partner-private-ip>` or `curl http://<partner-private-ip>` (use your partner's EC2 private IP)
   you should see succesful responses indicating that the private connectivity works as intended.
   - ![Ping public and private IPs](img/3b.7-ping-ips.png)

### 4. Monitor Your EC2

In this section, you will monitor your EC2 instance using CloudWatch.

#### Step 4.1: View CPU Utilization


#### Step 4.2: Create CloudWatch Alarm for High CPU Usage


#### Step 4.3: Run a script to overload CPU usage




## Part 2: Infrastructure as Code

In this section, you will recreate your infrastructure using Terraform, learning infrastructure-as-code principles.

### 1. Bootstrap Your Git Repository


### 2. Set Up State Bucket for Terraform


### 3. Develop Your Solution Using Terraform



## Extra Credit


### Extra Credit 1: Connect to your EC2 Instance through SSH
We have connected to our EC2 instance using sessions manager. This is more secure, as we don´t need to open ports to the internet, but it relies on AWSs proprietary technology. Another way to connect to our instance is through SSH. In section 2.3 we added the vockey as a trusted key for our EC2 instance. We can download this key from AWS Academy and try to access our EC2 instance using SSH.
![Access vockey Key](img/5.1-access-vockey.png)

### Extra Credit 2: Build a Python web app

Right now, nginx is returning a static message when we access the web server. However, we can use a programming language like Python to return dynamic content. You can use nginx, uvicorn and FastAPI to be able to respond to HTTP requests with dynamic content generated by Python modules. You can start to learn about this configuration [here](https://fastapi.tiangolo.com/deployment/manually/#run-a-server-manually)


## Resources

- [AWS VPC Documentation](https://docs.aws.amazon.com/vpc/)
- [Terraform AWS Provider Documentation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [CloudWatch Documentation](https://docs.aws.amazon.com/cloudwatch/)
- [EC2 User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/)

## Submission

You will need to create one lab report per team. At the bare minimum, it should include:
1. Names and student numbers of team members
2. Screenshots of your working web server (public IP access)
3. Screenshot of VPC peering connection status
4. Screenshot of connectivity with your partner team through private IP
5. Screenshot of CloudWatch alarm configuration
6. Link to your GitHub repository with Terraform code

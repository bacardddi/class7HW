Steps to build a EC2

1-Sign in to the AWS Console and Navigate to EC2
Go to aws.amazon.com and sign in to your AWS account. 
From the Services menu, select EC2 from the Compute section. 

2-Launch a New Instance
Click the prominent Launch Instance button on the EC2 dashboard. 

3-Choose an Amazon Machine Image (AMI)
Select an AMI, which is the operating system template for your instance, choose Amazon Linux. 

4-Choose an Instance Type
Select the instance type for your EC2. 
The t2.micro instance or t3.micro free tier

5-Create a Key Pair
Create a new key pair to securely access your instance. 
Download the private key file  

6-Configure Network Settings
Set up the security group to control inbound and outbound network traffic. 
 

7-Add Storage
Configure the storage volume (usually an EBS volume) that will be attached to your instance. 
Review and Launch
Review your configuration and click the Launch Instance button to start the creation process. 

8-Go to advance details and Add Script
Take the script from Theo's repo


EC2 TEAR DOWN STEPS 

1-Navigate to the EC2 Dashboard: In the search bar at the top, type "EC2" and select it from the "Services" menu. 

2-Select Instances: In the EC2 Dashboard, click on "Instances" in the left-hand navigation pane to see a list of your instances. 

3-Choose the Instance to Terminate: Tick the checkbox next to the specific instance you wish to tear down. 

4-Terminate the Instance: Click on the "Instance state" dropdown at the top of the page and select "Terminate instance". 

5-Confirm Termination: A confirmation popup will appear. Click "Terminate" to confirm. 
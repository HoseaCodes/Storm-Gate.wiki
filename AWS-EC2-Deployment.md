A step-by-step guide guide for deploying a NodeJS Application on AWS EC2 using NGINX. The AMI used here is Amazon Linux 2 AMI.

1. Starting out with EC2.
1. Build a Linux instance.
1. Connect via SSH to your instance.
1. Install Dependencies.
1. Upload your code to the server from GitHub.
1. Launch your node app using pm2.
1. Set up nginx to run your app on port 80.

## Starting out with EC2

Click on instances in the Instances section of the EC2 dashboard. A window with a series of steps will open up when you click on ‘Launch Instance’. Ensure that the ‘Free tier only’ option is selected. 

## Build a Linux instance.

### Change to root user

```Sudo```: Super User Do; allows a user with proper permissions to execute a command as another user, such as the superuser.

```su```: Switch User; allows you to switch to another user account without logging out of your current terminal session.

the ```-``` flag is used to preserve the environment variables

### Install nvm

nvm is a version manager for nodejs. It allows you to install multiple versions of nodejs and switch between them easily.

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.34.0/install.sh | bash
```

### Activate nvm

We need to activate nvm so that we can use it in the current terminal session

```bash
. ~/.nvm/nvm.sh
```

### Install node

Install the latest version of node using nvm

```bash
nvm install node
```

### Install git

Git is need to clone the repo we created earlier

```bash
yum install git -y
```
### Check if node is installed

We have the latest version of node installed

```bash
node -v
```

### Check if git is installed

```bash
git --version
```

Run these commands (for AWS Linux 2):

install Nginx

```bash
sudo amazon-linux-extras list | grep nginx
sudo amazon-linux-extras enable nginx1
sudo yum clean metadata
sudo yum -y install nginx
```
or 

```bash
sudo yum install nginx
```
see reference for [beginners](http://nginx.org/en/docs/beginners_guide.html)

To verify installation

```bash
nginx -v
```

After installing nginx, let’s configure it.

```bash
sudo vim /etc/nginx/nginx.conf
```

to open the nginx config file, and in the “http” section, add this entry:

```bash
server {
        server_name my-app.example.com;
        location / {
                proxy_pass http://localhost:3000/;
        }
}
```

Then type ```:wq``` to exit the vim editor.

Run ```sudo nginx -t``` to check if the config file has any syntax error.

Run ```sudo service nginx restart``` to restart the nginx so it could load the new config.

To start Nginx, type

```bash
$ sudo service nginx start
```

Then run ```sudo service nginx status``` to check if nginx is running.

So we have finished configuring the nginx, the next step is to install certbot for generating free Let’s Encrypt SSL certificate for our reverse proxy we just configured.

Run those commands to install certbot:

```bash
sudo yum -y install yum-utils
sudo yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
sudo yum-config-manager --enable rhui-REGION-rhel-server-extras rhui-REGION-rhel-server-optional
sudo yum install certbot
sudo yum install python3-certbot-nginx
```
Finally, run ``sudo certbot --nginx`` and follow the prompts to generate certificate for the domain.



## Cloning your repository to the EC2 Instance

1. Go to Github or any repositories you’re using
2. Copy the project URL
3. Type git clone <YOUR REPOSITORY URL>
4. cd into the folder
5. Do npm install
6. To check if your application is working perfectly, run it by npm start or node app.js
7. Then install pm2 process manager to keep your app up and running
8. Open up your browser and enter your public IP followed by your app’s port number (e.g. http://<PUBLICIP>:<PORT NUMBER>). You will be able to see your application loading.

## References

- https://rajsm139.medium.com/deploy-a-nodejs-application-on-aws-ec2-using-amazon-linux-2-ami-and-nginx-26e49a4657fc
- https://steve-mu.medium.com/setup-ec2-with-nginx-reverse-proxy-and-ssl-certificate-by-lets-encrypt-b3feeaf4195f
- https://www.youtube.com/watch?v=yhiuV6cqkNs
- https://github.com/saasscaleup/nodejs-ssl-server
- https://medium.com/@chiragmehta900/deploy-a-node-js-application-on-aws-ec2-with-nginx-with-ssl-47fb163d0909
- https://www.youtube.com/watch?v=oHAQ3TzUTro
- https://www.youtube.com/watch?v=_EBARqreeao
- https://dev.to/drsimplegraffiti/from-code-to-the-cloud-a-step-by-step-guide-to-deploying-your-nodejs-app-on-aws-ec2-4300
- https://dev.to/ashirbadgudu/nginx-installation-https-ssl-setup-with-certbot-in-aws-ec2-1ee6
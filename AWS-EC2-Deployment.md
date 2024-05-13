A basic setup guide for deploying a NodeJS Application on AWS EC2 using NGINX. The AMI used here is Amazon Linux 2 AMI.

install Nginx

‘’’bash
$ sudo yum install nginx
‘’’

To verify installation

‘’’bash
$ nginx -v
‘’’

To start Nginx, type

‘’’bash
$ sudo service nginx start
‘’’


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

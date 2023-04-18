# SNP_MULTIVARIANT DEPLOYMENT DOCUMENT:

## AWS EC2 instance details:

    Instance IP : 18.221.125.106 
    username : ubuntu
    Private key : variants_demo.pem
    File Location : /mnt/disks/locidisk/projects/snpvariantcalling/versison2


    Ports : 15672,6100,3000,3100,443,80,443

    rabitmq 	: 15672  
	DB name 	: snpvariantcalling
	API 		: http://localhost:7070
	Nginx APi 	: 6100
	Nginx APP 	: 3000
	

    Methodology : To run this application on web


     web : https://demo.variants.karyosoft.com



 ## 1 : Remote Server Connection Procedure : 
 
 To connect the remote EC2 instance with ssh key pair:

              ssh -i "/home/ranganathan/.ssh/variants_demo.pem" ubuntu@18.221.125.106  


 ## 2 : Create this path on remote server

             root path : /mnt/disks/locidisk/projects/snpvariantcalling/version2    

 ## 3 : for preparing new instance  

              sudo apt update  

   ### 3.1 : Install Node & NPM 
              
 Ref :  https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-18-04 

                   curl -sL https://deb.nodesource.com/setup_14.x | sudo -E bash - 
                
                   sudo apt-get install -y nodejs 

 Check node version and npm version

                   node -v 
                   
                   npm -v 

 Expected Output  
                    
                   14.21.3

   ### 3.2 : Install Mongo DB 

  Ref :  https://www.digitalocean.com/community/tutorials/how-to-install-mongodb-on-ubuntu-18-04-source 

                   curl -fsSL https://www.mongodb.org/static/pgp/server-4.4.asc | sudo apt-key add - 

                   apt-key list 

                   echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu bionic/mongodb-org/4.4 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.4.list 

                   sudo apt update 

                   sudo apt install mongodb-org 

                   sudo systemctl enable mongod.service 

                   sudo systemctl start mongod.service 

                   sudo systemctl status mongod

                   sudo systemctl restart mongod

  ### 3.3 : Install node js PM2

  Ref :  https://pm2.keymetrics.io/docs/usage/process-management/ 

                   sudo npm install -g pm2     


  ### 3.4 : Install Nginx  

  Ref : https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-20-04

                  sudo apt update
	
                  sudo apt install nginx
	            
                  sudo systemctl status nginx

                  sudo systemctl start nginx 

	              sudo systemctl stop nginx 

                  sudo systemctl restart nginx


   check Nginx config   
                
                  cat /etc/nginx/sites-available/default


  ### 3.5 : Install Docker  

                   
	              sudo apt install docker.io
	
  Start and Automate Docker
	
                  sudo systemctl start docker

	              sudo systemctl enable docker

  Check Version
	              
                  docker --version

  ### 3.6 : Install Docker-Compose 

                   	sudo curl -L https://github.com/docker/compose/releases/download/1.29.2/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose

                    sudo chmod +x /usr/local/bin/docker-compose

                    sudo usermod -aG docker ubuntu

	                sudo chown ubuntu:ubuntu /var/run/docker.sock

	                docker-compose --version

## 4 :  Build configuration (Before Build)

          
### 4.1 : Angular Build  

              
4.1.1 : Open **`environment.prod.ts`**  

                        change the api_url to  web address

4.1.2 : Create a Build file in  Angular

                         ng build --prod --base-href / --output-hashing=all
### 4.2 : API Build  

4.2.1 : Open **`app/config/API.config.js`** 
               
               Need to Change path of  

                          uploadpath
	                      resultspath
	                      S3bucketpath
	                      Deployment_Environment   

                       According to our Server root path   


4.2.2 :Open **`app/config/db.config`**  

                         module.exports = {
	                         url: "mongodb://localhost:27017/snpvariantcalling"
	                     };  
          
 ### 4.3 : Scheduler Build    

4.3.1 : Open **`scheduler/config/API.config.js`**

                      Need to Change path of  

                          resultspath
	                      shell_scriptPath
	                      baseAPIurl
	                      Deployment_Environment 

                       According to our Server root path   

4.3.2 :Open **`scheduler/config/db.config`**  

                         module.exports = {
	                         url: "mongodb://localhost:27017/snpvariantcalling"
	                     };  


 ### 4.4 : Worker Build 

 4.4.1 : Open **`worker/config/API.config.js`** 

                            Need to Change path of  

                                resultspath
                                shell_scriptPath
                                baseAPIurl
                                Deployment_Environment 

                            According to our Server root path              

      
 ### 4.5 : Check **`forkerchild.js`**  

                      check forkedchild.js on worker folder

                      the mini conda path needs to be like this /home/ubuntu/miniconda3/bin/conda in that script

 example path

                       ubuntu@ip-172-31-35-113:~$ pwd
	                    
                       /home/ubuntu
 
                       ubuntu@ip-172-31-35-113:~$ ls
	 
                       anaconda3  miniconda3
                    
                       ubuntu@ip-172-31-35-113:~$

                    while installing conda we gave folder as "miniconda3" on /home/ubuntu
                    so the above path should like as (which we given in forkerchild.js).

	                   /home/ubuntu/miniconda3/bin/conda
 example

                        child.stdin.write(`
                                    __conda_setup="$('/home/ubuntu/miniconda3/bin/conda' 'shell.bash' 'hook' 2> /dev/null)"
                                    if [ $? -eq 0 ]; then
                                        eval "$__conda_setup"
                                    else
                                        if [ -f "/home/ubuntu/miniconda3/etc/profile.d/conda.sh" ]; then
                                            . "/home/ubuntu/miniconda3/etc/profile.d/conda.sh"
                                        else
                                            export PATH="/home/ubuntu/miniconda3/bin:$PATH"
                                        fi
                                    fi
                                    unset __conda_setup
                            `+ "\n")


## 5 : Nginx Config File Location (in Server)

            cd /etc/nginx/sites-available

            sudo systemctl stop nginx

            cp default default.bak

            sudo nano default 

            (now we need to replace the server nginx default file with our local machine nginx file)

            sudo nginx -t

            sudo systemctl restart nginx


## 6 : Create a folder in below structure under root path
**`/mnt/disks/locidisk/projects/snpvariantcalling/version2`**         


            sudo mkdir app

            sudo mkdir api

            sudo mkdir worker

            sudo mkdir scheduler

            sudo mkdir files

            sudo mkdir script

            sudo mkdir dbseed

            sudo mkdir rabitmq

 ## Under files folder 
 **`/mnt/disks/locidisk/projects/snpvariantcalling/version2/files`**  

            mkdir output
     
            mkdir uploadfile
    
            mkdir s3bucket


## 7: Copy the code local machine to remote machine:

        Using file zila for move the local files to remote server.
        Remote server denied to move the file to use for folder permission command
            sudo chown -R ubuntu:ubuntu foldername

        After ng-build –prod, copy the dist file and move to the remote server
            copy dist/project file to remote server client folder

        Move the api file to remote server
            copy entire server files to remote server api folder

        Move required files to remote server 
            copy worker,scheduler,script,dbseed,rabitmq         




## 8 : Add Symbolic Link for script folder  


             ln -s /mnt/disks/locidisk/projects/snpvariantcalling/version2/script ~/variantscript

             ls ~/variantscript


## 9 : Assume we have rabbitmq.conf comes from git hub

             cd ~/.docker-conf

             mkdir -p rabbitmq/data

             mkdir -p rabbitmq/log
             
             sudo cp /mnt/disks/locidisk/projects/snpvariantcalling/version2/rabitmq/rabbitmq.conf ~/.docker-conf/rabbitmq/


## 10 : Open rabitmq folder 
**`/mnt/disks/locidisk/projects/snpvariantcalling/version2/rabitmq`**   

             docker-compose up -D

## 11 : Open api folder 
**`/mnt/disks/locidisk/projects/snpvariantcalling/version2/api`**                      

              npm install
              
              pm2 start server.js --node-args="--max_old_space_size=5120" --name "variantapi"


## 12 : Open Scheduler folder 
**`/mnt/disks/locidisk/projects/snpvariantcalling/version2/scheduler`**  
        
              npm install

              pm2 start bree.js --node-args="--max_old_space_size=5120" --name "scheduler"

## 13 : Open worker folder 
**`/mnt/disks/locidisk/projects/snpvariantcalling/version2/worker`**  
                                
              npm install


## 14 : For GPU or CPU multivariant
        
              pm2 start worker_Multi.js  --name "multivariant1" -- "1" "0"

              pm2 start worker_Multi.js  --name "multivariant2" -- "1" "1"
              
              pm2 start worker_Multi.js  --name "multivariant3" -- "1" "2"
              
              pm2 start worker_Multi.js  --name "multivariant4" -- "1" "3"


## 15 : Start worker Single variant
              
              pm2 start worker_Single.js  --name "singlevariant"


## 16 : Import Mongo db using json file

DB NAME : snpvariantcalling

              mongoimport --db snp --collection steps --file "/mnt/disks/snp/dbseed/steps.json" --jsonArray 
              mongoimport --db snp --collection users --file "/mnt/disks/snp/dbseed/users.json" --jsonArray   

## 17 : Mongo Container  

              Ref : https://www.thepolyglotdeveloper.com/2019/01/getting-started-mongodb-docker-container-deployment/

              docker run -d --name db -v /mnt/workspace/mongodb -p 27017:27017 mongo:latest


              mongoimport -d snpvariantcalling -c steps --file /data/karyosoft/variants/dbseed/steps.json --jsonArray 

              mongoexport --db snpvariantcalling --collection steps --type=json --out stepsbkp.json


## 18 : Conda Installation 
 
## 18.1 : Install mini conda in linux 

               Ref : https://docs.conda.io/en/latest/miniconda.html

               version : Miniconda3-py37_4.8.3-Linux-x86_64.sh


	           wget https://repo.anaconda.com/miniconda/Miniconda3-py37_4.8.3-Linux-x86_64.sh
	
	           sha256sum Miniconda3-py37_4.8.3-Linux-x86_64.sh
	
	           bash Miniconda3-py37_4.8.3-Linux-x86_64.sh

 
## 18.2 : Give access to executable for all shell scripts

                 find . -name "*.py" -exec chmod +x {} \;
                 
                 find . -name "*.sh" -exec chmod +x {} \;

## 18.3 : Convert .sh to linux format 

                 sudo apt-get install dos2unix

                 find . -name "*.sh" -exec dos2unix {} \;

                 eg :  dos2unix s001.sh
               
  
 
## 19: R Package Installation 
  
#### Activate Genomics and Install the R packages
  
#### conda activate genomics
  
#### R
                  install.packages('gplots')
                  install.packages("gsalib")    



## 20 : Certbot  Installation   

a.	To Install certbot , Run below command in terminal
		
		   sudo apt-get install certbot
	
b.	Create Certificate for domain name
	
		   sudo certbot certonly -d demo.variants.karyosoft.com -d www.demo.variants.karyosoft.com

## Once you run the command it will ask for Questions As below 
				
                How would you like to authenticate with the ACME CA?
				- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
				1: Spin up a temporary webserver (standalone)
				2: Place files in webroot directory (webroot)
				- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
				Select the appropriate number [1-2] then [enter] (press 'c' to cancel): 1
				Plugins selected: Authenticator standalone, Installer None
				Enter email address (used for urgent renewal and security notices) (Enter 'c' to
				cancel): technical_support@karyosoft.com

				- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
				Please read the Terms of Service at
				https://letsencrypt.org/documents/LE-SA-v1.2-November-15-2017.pdf. You must
				agree in order to register with the ACME server at
				https://acme-v02.api.letsencrypt.org/directory
				- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
				(A)gree/(C)ancel: A

				- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
				Would you be willing to share your email address with the Electronic Frontier
				Foundation, a founding partner of the Let's Encrypt project and the non-profit
				organization that develops Certbot? We'd like to send you email about our work
				encrypting the web, EFF news, campaigns, and ways to support digital freedom.
				- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
				(Y)es/(N)o: N
				Obtaining a new certificate
				Performing the following challenges:
				http-01 challenge for loci.test.karyosoft.com
				http-01 challenge for www.loci.test.karyosoft.com
				Waiting for verification...
				Cleaning up challenges

				IMPORTANT NOTES:
				 - Congratulations! Your certificate and chain have been saved at:
				   /etc/letsencrypt/live/loci.test.karyosoft.com/fullchain.pem
				   Your key file has been saved at:
				   /etc/letsencrypt/live/loci.test.karyosoft.com/privkey.pem
				   Your cert will expire on 2021-10-07. To obtain a new or tweaked
				   version of this certificate in the future, simply run certbot
				   again. To non-interactively renew *all* of your certificates, run
				   "certbot renew"
				 - Your account credentials have been saved in your Certbot
				   configuration directory at /etc/letsencrypt. You should make a
				   secure backup of this folder now. This configuration directory will
				   also contain certificates and private keys obtained by Certbot so
				   making regular backups of this folder is ideal.
				 - If you like Certbot, please consider supporting our work by:

				   Donating to ISRG / Let's Encrypt:   https://letsencrypt.org/donate
				   Donating to EFF:                    https://eff.org/donate-le

 c.     Make sure certificate is generated with domain name 
                  
                    sudo ls /etc/letsencrypt/live/    

 d.     Create a new folder in root location for certification backup(/mnt/disks/locidisk/projects/snpvariantcalling/version2)

                    sudo mkdir certs 
                    
                    cp /etc/letsencrypt/live/loci.test.karyosoft.com/fullchain.pem /mnt/disks/locidisk/projects/snpvariantcalling/version2/certs

                    cp /etc/letsencrypt/live/loci.test.karyosoft.com/privkey.pem /mnt/disks/locidisk/projects/snpvariantcalling/version2/certs




## Necessary Tools version 

 We don't need to install it manually 

     trim-galore               0.6.5                         0    bioconda
     samtools                  1.7                           1    bioconda
     python                    3.7.9                h7579374_0
     bedtools                  2.29.2               hc088bd4_0    bioconda
     picard                    2.23.8                        0    bioconda
     bwa                       0.7.17               hed695b0_7    bioconda
     gatk4                     4.1.9.0                  py39_0    bioconda
     snpeff                    5.0                           0    bioconda

     Python 3.7.9
     conda 4.8.3



                            
              

                                       
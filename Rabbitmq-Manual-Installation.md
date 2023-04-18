## Node GPG Warning Solve
    
    cd /usr/share/keyrings/
    sudo chmod 644 /usr/share/keyrings/nodesource.gpg
    cd /etc/apt/sources.list.d
    sudo chmod 644 nodesource.list nodesource.list.save
    sudo apt update
    
    
## Installing Rabbitmq Using shellscript
    
Ref : https://www.rabbitmq.com/install-debian.html#apt-quick-start-cloudsmith (using CloudSmith Quickstart)
    
    sudo nano install.sh
    sudo chmod +x install.sh
    sudo /home/ubuntu/install.sh
    sudo apt update



## Fix for GPG (No Public key)

### Changing Permission for Keyrings
    
    cd /usr/share/keyrings
    sudo chmod 644 erlang.gpg io.cloudsmith.rabbitmq.9F4587F226208342.gpg io.cloudsmith.rabbitmq.E495BB49CC4BBE5B.gpg io.packagecloud.rabbitmq.gpg net.launchpad.ppa.rabbitmq.erlang.gpg
    
### Changing Permission for SourceList    
    
    cd /etc/apt/sources.list.d
    sudo chmod 644 rabbitmq.list
    sudo apt update
    sudo apt list --upgradable

### Installation Rabbitmq After Fixing  errors
**`(Moving for home directory to install rabbitmq-server -y --fix-missing)`**
    
    cd 
    sudo apt-get install rabbitmq-server -y --fix-missing
    sudo systemctl status rabbitmq-server


### Enabling of Rabbitmq Server services
    
    systemctl is-enabled rabbitmq-server.service
    sudo systemctl enable rabbitmq-server  

### Enabling of Rabbitmq management plugin 

    sudo rabbitmq-plugins enable rabbitmq_management
    
### Changing Permission Rabbitmq (if error occurs on rabbitmq-plugins enable rabbitmq_management)  
    
    ls -al /etc/rabbitmq/enabled_plugins (default : Root rabbitmq need to change chmod 640)
    sudo chmod 640 /etc/rabbitmq/enabled_plugins
    sudo systemctl status rabbitmq-server
    ss -tunelp | grep 15672
    
    
### Adding our Rabbitmq.conf file    
    
    sudo nano /etc/rabbitmq/rabbitmq.conf  
    sudo systemctl restart rabbitmq-server    
    sudo chmod 644 rabbitmq.conf
    sudo systemctl status rabbitmq-server  
    journalctl -f -u rabbitmq-server

   
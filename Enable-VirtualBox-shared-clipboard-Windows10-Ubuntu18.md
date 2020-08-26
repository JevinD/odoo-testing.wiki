sudo apt update

#enable shared clipboard
sudo apt install virtualbox-guest-utils virtualbox-guest-dkms
insert Guest Additions CD image
Restart machine

#give user sudo privileges
usermod -aG sudo username


sudo su - postgres
createuser -s -d odoo

#Step4: Add PostgreSQL user for Odoo
su - postgres
createuser -s -d odoo
psql
\password odoo
pass: odoo
\q
psql -h localhost -U odoo template1
\q
exit

#Step5: (as root) Add system user
adduser odoo
pass: odoo

#give user sudo privileges
usermod -aG sudo username


#Step6: Download Odoo source code
cd /opt
git clone https://github.com/ursais/template-project -b 11.0 odoo

#Step7: Change the ownership to Odoo user and sync git repo
chown -R odoo:odoo odoo
su - odoo
cd /opt/odoo
sudo apt install vim
vim .gitmodules # (replace git@github.com: by https://github.com/)
#overwrite read-only file
http://geekyboy.com/archives/629

#install pgadmin4
sudo apt install curl
curl https://www.pgadmin.org/static/packages_pgadmin_org.pub | sudo apt-key add
# Create the repository configuration file:
sudo sh -c 'echo "deb https://ftp.postgresql.org/pub/pgadmin/pgadmin4/apt/$(lsb_release -cs) pgadmin4 main" > /etc/apt/sources.list.d/pgadmin4.list && apt update'
sudo apt install pgadmin4
# Install for desktop mode only:
sudo apt install pgadmin4-desktop
# install for web mode only: 
sudo apt install pgadmin4-web 
# Configure the webserver, if you installed pgadmin4-web:
sudo /usr/pgadmin4/bin/setup-web.sh

sudo apt update sudo apt install software-properties-common apt-transport-https wget wget -q https://packages.microsoft.com/keys/microsoft.asc -O- | sudo apt-key add - sudo add-apt-repository "deb [arch=amd64] https://packages.microsoft.com/repos/vscode stable main" sudo apt install code

sudo apt install git-all git clone https://github.com/odoo/odoo.git git clone https://github.com/odoo/enterprise.git

sudo apt-get install python3.6 sudo apt-get install python3-pip python3 --version pip3 --version

sudo apt install postgresql postgresql-client sudo -u postgres createuser -s $USER createdb $USER sudo apt install python3-dev libxml2-dev libxslt1-dev libldap2-dev libsasl2-dev
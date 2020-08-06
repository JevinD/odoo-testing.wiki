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

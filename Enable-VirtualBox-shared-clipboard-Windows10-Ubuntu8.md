# Install VSCode
sudo apt update
sudo apt install software-properties-common apt-transport-https wget
wget -q https://packages.microsoft.com/keys/microsoft.asc -O- | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://packages.microsoft.com/repos/vscode stable main"
sudo apt install code

sudo apt install git-all
git clone https://github.com/odoo/odoo.git
git clone https://github.com/odoo/enterprise.git

sudo apt-get install python3.6
sudo apt-get install python3-pip
python3 --version
pip3 --version

sudo apt install postgresql postgresql-client
sudo -u postgres createuser -s $USER
createdb $USER
sudo apt install python3-dev libxml2-dev libxslt1-dev libldap2-dev libsasl2-dev
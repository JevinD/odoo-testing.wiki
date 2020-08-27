## visual studio code install
* sudo rpm --import https://packages.microsoft.com/keys/microsoft.asc
* sudo nano /etc/yum.repos.d/vscode.repo
### copy into file
[code]
name=Visual Studio Code
baseurl=https://packages.microsoft.com/yumrepos/vscode
enabled=1
gpgcheck=1
gpgkey=https://packages.microsoft.com/keys/microsoft.asc
* sudo dnf install code
## install General dependencies
sudo dnf install python3 python3-devel git gcc redhat-rpm-config libxslt-devel bzip2-devel openldap-devel libjpeg-devel freetype-devel

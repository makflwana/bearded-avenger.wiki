CentOS - Requirements

bash
```
yum upgrade
yum install wget
```            
Install pip:
bash
```
sudo rpm -iUvh http://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
sudo yum install -y gcc python-pip python-devel git libffi-devel openssl-devel
```                        
Bearded Avenger:
bash
```
git clone https://github.com/csirtgadgets/bearded-avenger.git
cd into bearded-avenger
wget https://bootstrap.pypa.io/ez_setup.py && python ez_setup.py
pip install -r requirements.txt
sudo bash deployment/easybutton.sh
sudo su - cif
csirtg-smrt -d --test -r /etc/cif/rules/default/csirtg.yml
cif --itype ipv4
```            

Remote Server setup                        
bash
```
gedit /etc/cif.env 
Add CIF_HTTPD_LISTEN=0.0.0.0 to the file. 
```

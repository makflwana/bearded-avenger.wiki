CentOS Client Setup

bash
```
yum update
```

Install pip and other requirements"
bash
```
sudo rpm -iUvh http://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
sudo yum install -y gcc python-pip python-devel git libffi-devel openssl-devel
```            
            
Bearded-Avenger Python SDK for Client 
bash
```
https://github.com/csirtgadgets/bearded-avenger-sdk-py.git
pip install -r requirements.txt
pip install git+https://github.com/csirtgadgets/bearded-avenger-sdk-py
```
                        
Change environment variable for connection:
bash
```
sudo su
echo 'export CIF_REMOTE_ADDR=http://<ip:5000>' >> $HOME/.bashrc
```
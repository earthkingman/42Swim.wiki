|작성자|작성일시|
|-|-|
| earthkingman | 2021-10-16 |
----
#### EC2 접속
```
chmod 400 42stackoverflow.pem

ssh -i 42stackoverflow.pem ec2-user@3.36.121.236
```
####  환경 구성
- 업데이트
```
  sudo yum update
```

- nginx 
```
	sudo amazon-linux-extras install nginx1.12
    	sudo systemctl start nginx
  
```
- git
```
  sudo yum install git

```
- nodejs
```
  wget https://nodejs.org/dist/v14.17.0/node-v14.17.0-linux-x64.tar.xz tar xvf node-v14.17.0-linux-x64.tar.xz cd node-v14.17.0-linux-x64/
  tar xvf node-v14.17.3-linux-x64.tar.xz
```

- 한국 시간대로 변경
```
  vi ~/.bash_profile

  TZ='Asia/Seoul'; export TZ

  source ~/.bash_profile
```

- 마리아 디비 설치
  ```
  vi /etc/yum.repos.d/MariaDB.repo 
  
  ```
  
밑의 내용 작성

```
# MariaDB 10.6 CentOS repository list
# http://mariadb.org/mariadb/repositories/
[mariadb]
name = MariaDB
baseurl = http://yum.mariadb.org/10.6/centos7-amd64
gpgkey=https://yum.mariadb.org/RPM-GPG-KEY-MariaDB
gpgcheck=1
```
  sudo yum install MariaDB-server MariaDB-client

  sudo systemctl start mariadb

  sudo mariadb-secure-installation
```

 - .env 파일 생성

- awsconfig.json 파일 생성

- redis 설치
```
sudo amazon-linux-extras install redis6

sudo systemctl start redis
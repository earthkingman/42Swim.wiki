# nginx 실행

sudo systemctl start nginx


# ec2 서버 시간 설정

vi ~/.bash_profile

TZ='Asia/Seoul'; export TZ

source ~/.bash_profile

# Database Timezone 설정

sudo cp /usr/share/zoneinfo/Asia/Seoul /etc/localtime

sudo service mysql restart

# Database 실행

sudo systemctl start mariadb

sudo systemctl start redis



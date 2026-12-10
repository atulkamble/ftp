# FTP | Amazon Linux 2023 

## Add SG - Inbound Rules

| Security Group | Direction | Protocol | Port Range | Source | Purpose |
|---|---|---|---|---|---|
| SG | Inbound | TCP | 21 | `0.0.0.0/0` | FTP control connection |
| SG | Inbound | TCP | 30000–30010 | My IP or `0.0.0.0/0` | Passive FTP data connections |

## Install FTP
```
sudo dnf install -y --releasever=latest vsftpd
sudo useradd -m ftpuser
cat /etc/passwd
sudo passwd ftpuser >> ftp >> ftp
sudo install -d -o root -g root -m 755 /srv/ftp/ftpuser
sudo install -d -o ftpuser -g ftpuser -m 755 /srv/ftp/ftpuser/upload
sudo cp -n /etc/vsftpd/vsftpd.conf /etc/vsftpd/vsftpd.conf.bak
echo ftpuser | sudo tee /etc/vsftpd/lab_users >/dev/null
```
## Configure Service File
```
sudo tee /etc/vsftpd/vsftpd.conf >/dev/null <<'EOF'
listen=YES
anonymous_enable=NO
local_enable=YES
write_enable=YES
pam_service_name=vsftpd
userlist_enable=YES
userlist_deny=NO
userlist_file=/etc/vsftpd/lab_users
chroot_local_user=YES
local_root=/srv/ftp/ftpuser
pasv_enable=YES
pasv_address=YOUR_EC2_PUBLIC_IP
pasv_min_port=30000
pasv_max_port=30010
EOF
```
## Enable and Start Service
```
sudo systemctl enable vsftpd
sudo systemctl restart vsftpd
sudo systemctl status vsftpd --no-pager
```
## Upload File from either local or within instance itself
```
echo "Hello from my Mac" > ftp-test.txt
ls
cat ftp-test.txt
```
## file operations 
```
curl -v --user ftpuser "ftp://54.196.73.81:21/upload/"
curl --user ftpuser --upload-file ftp-test.txt "ftp://54.196.73.81:21/upload/ftp-test.txt"
curl --user ftpuser "ftp://54.196.73.81:21/upload/ftp-test.txt"
```

## Check Running Port of FTP
```
sudo lsof -i :21
```

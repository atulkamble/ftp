# FTP | Amazon Linux 2023 

| Security Group | Direction | Protocol | Port Range | Source | Purpose |
|---|---|---|---|---|---|
| SG | Inbound | TCP | 21 | `0.0.0.0/0` | FTP control connection |
| SG | Inbound | TCP | 30000–30010 | My IP or `0.0.0.0/0` | Passive FTP data connections |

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
```
sudo systemctl enable vsftpd
sudo systemctl restart vsftpd
sudo systemctl status vsftpd --no-pager
```
# either local or within instaance
```
echo "Hello from my Mac" > ftp-test.txt
ls
cat ftp-test.txt
```
# file operations 
```
curl -v --user ftpuser "ftp://54.196.73.81:21/upload/"
curl --user ftpuser --upload-file ftp-test.txt "ftp://54.196.73.81:21/upload/ftp-test.txt"
curl --user ftpuser "ftp://54.196.73.81:21/upload/ftp-test.txt"
```

# Check Port
```
sudo lsof -i :21
```

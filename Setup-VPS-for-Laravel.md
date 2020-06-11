1. Install Nginx
* Install
`
sudo apt-get update
sudo apt-get install
`
* Adjust firewall
- Enable Nginx firewall
`
sudo ufw enable
`
- Show list application profiles:
`
sudo ufw app list
`
- Nếu chỉ sử dụng HTTP:
`
sudo ufw allow 'Nginx HTTP'
`


# instalação do virtualBox no Debian13

```
sudo apt update && sudo apt upgrade -y

sudo apt install -y binutils build-essential dkms linux-headers-$(uname -r) make curl gpg

curl -fsSL https://www.virtualbox.org/download/oracle_vbox_2016.asc | sudo gpg --dearmor -o /usr/share/keyrings/oracle-virtualbox-2016.gpg

echo "deb [arch=amd64 signed-by=/usr/share/keyrings/oracle-virtualbox-2016.gpg] https://download.virtualbox.org/virtualbox/debian trixie contrib" | sudo tee /etc/apt/sources.list.d/virtualbox.list

sudo apt update

sudo apt install -y virtualbox-7.2

sudo usermod -a -G vboxusers $USER
```
sudo rpi-update
sudo reboot

sudo apt-get update
sudo apt-get upgrade
sudo apt-get install apache2 -y
sudo apt-get install php7.0 -y
sudo apt-get install git -y

cd /var/www/html
git clone https://github.com/caloloc2/dispensador_pwm
sudo chmod -R 777 dispensador_pwm
cd dispensador_pwm

sudo python horarios.py
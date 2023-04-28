Для настройки статического IP можно использовать утилиты:
* sudo apt-get update
* sudo apt install network-manager
* sudo nmcli - отображение в консоли данных по адаптеру
* sudo ifconfig -a - отображение в консоли данных по адаптеру и адресам сети
* sudo nmtui - псевдографический интерфейс для настройки адаптера
* sudo ip a - данные по IP адресам
Настройка статического адреса
ip a
sudo netplan generate
cd /etc/netplan/
ls
sudo nano /etc/netplan/00-installer-config.yaml
Не забываем, что имя адаптера может отличаться и быть: eth0, eth1, ens32 и т.д.

[Конфигурационный файл 00-installer-config.yaml](https://github.com/rtt555/Ubuntu/blob/main/00-installer-config.yaml)

sudo netplan apply
ip a

!!!! Не забываем, что по NETBIOS пинги работать не будут, пока не отредактируем файл resolv.conf
sudo nano /etc/resolv.conf
В конец строки вставляем 
search corp.akelon.com
Настройка динамического адреса
ip a
sudo netplan generate
cd /etc/netplan/
ls
sudo nano /etc/netplan/00-installer-config.yaml
Не забываем, что имя адаптера может отличаться и быть: eth0, eth1, ens32 и т.д.

[Конфигурационный файл 00-installer-config.yaml](https://github.com/rtt555/Ubuntu/blob/main/00-installer-config.yaml_new)

sudo netplan apply
ip a
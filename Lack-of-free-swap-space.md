Проверяем объем SWAP файла командами
- free -m
- swapon

Должно быть примерно так:

![](https://raw.githubusercontent.com/rtt555/Ubuntu/main/Lack%20of%20free%20swap%20space/size.png)

Если там 0 - то делаем следующие команды:
1. sudo dd if=/dev/zero of=/swapfile bs=1M count=10240                                                 status=progress  (10240 - размер SWAP в мегабайтах)
2. sudo chmod 600 /swapfile
3. sudo mkswap /swapfile
4. sudo swapon /swapfile
5. sudo nano /etc/fstab

Добавить строку  и перезагрузиться, проверить первыми двумя командами размер
/swapfile none swap defaults 0 0

![](https://raw.githubusercontent.com/rtt555/Ubuntu/main/Lack%20of%20free%20swap%20space/defaults.png)


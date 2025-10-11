
Laboratorios del modulo II

Practica 1.

1. Actualice los repositorios del sistema (update & upgrade) y enumere los repositorios actualmente en uso en su servidor.

1- sudo apt update
2- sudo apt upgrade
3- cat /etc/apt/sources.list
4- ls /etc/apt/sources.list.d/

2. Proceda a buscar la herramienta en el cache de los repositorios a ver si se encuentra disponible.

1- sudo apt update
2- apt search bashtop

3. Instale la herramienta "Bashtop Resource Monitor"

1- sudo apt install bashtop

4. Desinstalar el paquete y sus configuraciones.

1- sudo apt purge bashtop -y
2- sudo apt autoremove -y
3- sudo apt clean


Practica 2

1. Cree un trabajo cron que actualice el sistema todas las tardes a las 11 p.m

1- sudo crontab -e
2- 0 23 * * * /usr/bin/apt update -y && /usr/bin/apt upgrade -y
3- Ctrl + O → Enter → Ctrl + X
4- sudo crontab -l

2. Programe su máquina para que se reinicie todos los domingos a las 3 a.m.

1- sudo crontab -e
2- # Reiniciar el sistema todos los domingos a las 3 a.m.
0 3 * * 0 /sbin/shutdown -r now
3- sudo crontab -l

3. Cree una tarea programada usando el comando "at" para que elimine el contenido de la carpeta /tmp dentro de 1 minuto. Mostrar el resultado con ls /tmp antes y después de la ejecución.

1- sudo apt update
2- sudo apt install at -y
3- sudo systemctl start atd
4- sudo systemctl enable atd
5- ls /tmp
6- echo "rm -rf /tmp/*" | at now + 1 minute
7- atq
8- ls /tmp


Practica 3

1. Valla a las configuraciones de su VM, cree un disco de 20GB y atachélo a su máquina virtual.

1- lsblk
2- sudo mkfs.ext4 /dev/sdb
3- sudo mkdir /mnt/nuevo_disco
4- sudo mount /dev/sdb /mnt/nuevo_disco

2. Reinicie el sistema, formatee el disco como una partición ext4, cree una carpeta en el escritorio y móntelo en dicha carpeta utilizando el comando mount.

1- sudo reboot
2- lsblk
3- sudo mkfs.ext4 /dev/sdb
4- mkdir -p /root/Desktop
5- mkdir /root/Desktop/nuevo_disco
6- sudo mount /dev/sdb /root/Desktop/nuevo_disco
7- lsblk

3. Entre al directorio y cree un archivo llamado AdrianAlcantara.txt

1- cd /root/Desktop/nuevo_disco
2- touch AdrianAlcantara.txt
3- ls

4. Desmonte la unidad y móntela en el directorio /mnt

1- cd /
2- sudo umount /root/Desktop/nuevo_disco
3- sudo mount /dev/sdb /mnt
4- cd /mnt
5- ls

RU:  
Столкнулся с тем, что ноутбук (Lenovo yoga 500-14idb) включает занижение частоты до 0,48ггц при подключении зарядки из-за bd prochot, т.к. ноутбук почти не греется, можно отключать эту защиту. Можно решать проблему с помощью программы Throttlestop, но это не лучшее решение. Патч для загрузчика Clover- лучше, но тоже не идеально. Лучше всего разблокировать скрытые настройки bios.  
[Разлочка биоса](https://patrikesn.wordpress.com/tag/bios-unlock-guide/), если кратко, то  
Записываем на флешку ubuntu и запускаем live cd, открываем терминал и вводим построчно:
*     sudo -i
      apt-get update
      apt-get install ghex
      chattr -i /sys/firmware/efi/efivars/OilSetup-88d1911c-ab4a-4335-9e9a-26be9081acc3
      ghex /sys/firmware/efi/efivars/OilSetup-88d1911c-ab4a-4335-9e9a-26be9081acc3
В 9 паре чисел меняем 1 на 0, сохраняем, перезагружаемся в биос.
![](https://github.com/Yorick55/Lenovo-500-14idb/blob/main/pics_for_instruction/1change.png)
В bios появилась вкладка advanced, где надо пройти по пути и указать следующее: Thermal configuration -> CPU Thermal configuration -> Bi-directional prochot -> disable. BD prochot отключен и больше не тормозит ноутбук.



EN:  
The problem is that the laptop (Lenovo yoga 500-14idb) turns on BD-prochot every time I plug in charger. Throttle stop utility is not better way to solv the problem. Clover loader patch is better, but unlock Advanced bios setting is the best way.  
[Bios unlock](https://patrikesn.wordpress.com/tag/bios-unlock-guide/), short instruction  
Record ubuntu to flash drive, boot from it in live cd, open terminal and write string-by-string:
*     sudo -i
      apt-get update
      apt-get install ghex
      chattr -i /sys/firmware/efi/efivars/OilSetup-88d1911c-ab4a-4335-9e9a-26be9081acc3
      ghex /sys/firmware/efi/efivars/OilSetup-88d1911c-ab4a-4335-9e9a-26be9081acc3
In the 9th pair of numbers change 1 to 0, save, reboot to bios.  
![](https://github.com/Yorick55/Lenovo-500-14idb/blob/main/pics_for_instruction/1change.png)
Now bios have advanced tab, where you can go to: Thermal configuration -> CPU Thermal configuration -> Bi-directional prochot -> disable. BD prochot disabled.

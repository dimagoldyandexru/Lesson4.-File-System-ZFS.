___
# Lesson4.-File-System-ZFS.
# Урок №4.Файловая система ZFS.Практические навыки работы с ZFS.

**Цель: научится самостоятельно устанавливать ZFS, настраивать пулы, изучить основные возможности ZFS;**
___
Исх. данные.-предварительно установленное и настроенное следующее ПО:  

Хостовая ОС                                             - Window 10 Home  
Установлено ПО                                          - Oracle VirtualBox v 7.2.4  
Гостевая система                                        - Ubuntu 24.04 Server  
Клиент для удаленного доступа по протоколам SSH         - PuTTY v.0.77  

___
Выполнение Д.З.  
Создаём виртуальную машину с Ubuntu 24.04 Server. Добавляем 8 дополнительных дисков по 512 MB.

Подключаемся по **ssh** к созданной виртуальной машине:  
```
`ssh -p 8022 user@50.50.50.60`
```
Переходим в root пользователя:
```
`user@ubuntuserver:~$ sudo -i`
[sudo] password for user:
```
Смотрим список всех дисков, которые есть в виртуальной машине: 
```
`root@ubuntuserver:~# lsblk`
NAME                      MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda                         8:0    0   20G  0 disk
├─sda1                      8:1    0    1M  0 part
├─sda2                      8:2    0  1.8G  0 part /boot
└─sda3                      8:3    0 18.2G  0 part
  └─ubuntu--vg-ubuntu--lv 252:0    0   10G  0 lvm  /
sdb                         8:16   0  512M  0 disk
sdc                         8:32   0  512M  0 disk
sdd                         8:48   0  512M  0 disk
sde                         8:64   0  512M  0 disk
sdf                         8:80   0  512M  0 disk
sdg                         8:96   0  512M  0 disk
sdh                         8:112  0  512M  0 disk
sdi                         8:128  0  512M  0 disk
```
Установим пакет утилит для ZFS:
```root@ubuntuserver:~# apt install zfsutils-linux```

Создаём пул из двух дисков в режиме RAID 1:
```
root@ubuntuserver:~# zpool create otus1 mirror /dev/sdb /dev/sdc
```
Создадим ещё 3 пула: 
```
root@ubuntuserver:~# zpool create otus2 mirror /dev/sdd /dev/sde
root@ubuntuserver:~# zpool create otus3 mirror /dev/sdf /dev/sdg
root@ubuntuserver:~# zpool create otus4 mirror /dev/sdh /dev/sdi
```
Смотрим информацию о пулах комапндой **zpool list**:
```
root@ubuntuserver:~# zpool list
NAME    SIZE  ALLOC   FREE  CKPOINT  EXPANDSZ   FRAG    CAP  DEDUP    HEALTH  ALTROOT
otus1   480M   111K   480M        -         -     0%     0%  1.00x    ONLINE  -
otus2   480M   122K   480M        -         -     0%     0%  1.00x    ONLINE  -
otus3   480M   111K   480M        -         -     0%     0%  1.00x    ONLINE  -
otus4   480M   116K   480M        -         -     0%     0%  1.00x    ONLINE  -
```
Команда **zpool list** показывает информацию о размере пула, количеству занятого и свободного места, дедупликации

Команда **zpool status** показывает информацию о каждом диске, состоянии сканирования и об ошибках чтения, записи и совпадения хэш-сумм. 
```
root@ubuntuserver:~# zpool status
  pool: otus1
 state: ONLINE
config:

        NAME        STATE     READ WRITE CKSUM
        otus1       ONLINE       0     0     0
          mirror-0  ONLINE       0     0     0
            sdb     ONLINE       0     0     0
            sdc     ONLINE       0     0     0

errors: No known data errors

  pool: otus2
 state: ONLINE
config:

        NAME        STATE     READ WRITE CKSUM
        otus2       ONLINE       0     0     0
          mirror-0  ONLINE       0     0     0
            sdd     ONLINE       0     0     0
            sde     ONLINE       0     0     0

errors: No known data errors

  pool: otus3
 state: ONLINE
config:

        NAME        STATE     READ WRITE CKSUM
        otus3       ONLINE       0     0     0
          mirror-0  ONLINE       0     0     0
            sdf     ONLINE       0     0     0
            sdg     ONLINE       0     0     0

errors: No known data errors

  pool: otus4
 state: ONLINE
config:

        NAME        STATE     READ WRITE CKSUM
        otus4       ONLINE       0     0     0
          mirror-0  ONLINE       0     0     0
            sdh     ONLINE       0     0     0
            sdi     ONLINE       0     0     0

errors: No known data errors
```
Добавим разные алгоритмы сжатия в каждую файловую систему:
```
root@ubuntuserver:~# zfs set compression=lzjb otus1
root@ubuntuserver:~# zfs set compression=lz4 otus2
root@ubuntuserver:~# zfs set compression=gzip-9 otus3
root@ubuntuserver:~# zfs set compression=zle otus4
```
Проверим, что все файловые системы имеют разные методы сжатия:
```
root@ubuntuserver:~# zfs get all | grep compression
otus1  compression           lzjb                   local
otus2  compression           lz4                    local
otus3  compression           gzip-9                 local
otus4  compression           zle                    local
```
Сжатие файлов будет работать только с файлами, которые были добавлены после включение настройки сжатия. 
Скачаем один и тот же текстовый файл во все пулы: 
```
root@ubuntuserver:~# for i in {1..4}; do wget -P /otus$i https://gutenberg.org/cache/epub/2600/pg2600.converter.log; done
```
Проверим, что файл был скачан во все пулы:
```
root@ubuntuserver:~# ls -l /otus*
/otus1:
total 22117
-rw-r--r-- 1 root root 41197086 Dec  2 08:31 pg2600.converter.log

/otus2:
total 18015
-rw-r--r-- 1 root root 41197086 Dec  2 08:31 pg2600.converter.log

/otus3:
total 10970
-rw-r--r-- 1 root root 41197086 Dec  2 08:31 pg2600.converter.log

/otus4:
total 40261
-rw-r--r-- 1 root root 41197086 Dec  2 08:31 pg2600.converter.log
```
Уже на этом этапе видно, что самый оптимальный метод сжатия у нас используется в пуле otus3.
Проверим, сколько места занимает один и тот же файл в разных пулах и проверим степень сжатия файлов:
```
root@ubuntuserver:~# zfs list
NAME    USED  AVAIL  REFER  MOUNTPOINT
otus1  21.8M   330M  21.6M  /otus1
otus2  17.7M   334M  17.6M  /otus2
otus3  10.9M   341M  10.7M  /otus3
otus4  39.5M   312M  39.3M  /otus4
root@ubuntuserver:~# zfs get all | grep compressratio | grep -v ref
otus1  compressratio         1.82x                  -
otus2  compressratio         2.23x                  -
otus3  compressratio         3.66x                  -
otus4  compressratio         1.00x                  -
```
получается, что алгоритм ***gzip-9*** самый эффективный по сжатию. 

**Определение настроек пула.**
Скачиваем архив в домашний каталог: 
```
root@ubuntuserver:/home/user# wget -O archive.tar.gz --no-check-certificate 'https://drive.usercontent.google.com/download?id=1MvrcEp-WgAQe57aDEzxSRalPAwbNN1Bb&export=download'
```
Разархивируем его:
```
root@ubuntuserver:/home/user# ll
total 7140
drwxr-x--- 4 user user    4096 Dec  5 11:28 ./
drwxr-xr-x 3 root root    4096 Nov 29 18:46 ../
-rw------- 1 user user      93 Dec  5 10:56 .bash_history
-rw-r--r-- 1 user user     220 Mar 31  2024 .bash_logout
-rw-r--r-- 1 user user    3771 Mar 31  2024 .bashrc
drwx------ 2 user user    4096 Nov 29 18:46 .cache/
-rw-r--r-- 1 user user     807 Mar 31  2024 .profile
drwx------ 2 user user    4096 Nov 29 18:46 .ssh/
-rw-r--r-- 1 user user       0 Nov 29 18:46 .sudo_as_admin_successful
-rw-r--r-- 1 root root 7275140 Dec  6  2023 archive.tar.gz
root@ubuntuserver:/home/user# tar -xzvf archive.tar.gz zpoolexport/ zpoolexport/filea zpoolexport/fileb
root@ubuntuserver:/home/user# ll
total 7144
drwxr-x--- 5 user user    4096 Dec  5 11:28 ./
drwxr-xr-x 3 root root    4096 Nov 29 18:46 ../
-rw------- 1 user user      93 Dec  5 10:56 .bash_history
-rw-r--r-- 1 user user     220 Mar 31  2024 .bash_logout
-rw-r--r-- 1 user user    3771 Mar 31  2024 .bashrc
drwx------ 2 user user    4096 Nov 29 18:46 .cache/
-rw-r--r-- 1 user user     807 Mar 31  2024 .profile
drwx------ 2 user user    4096 Nov 29 18:46 .ssh/
-rw-r--r-- 1 user user       0 Nov 29 18:46 .sudo_as_admin_successful
-rw-r--r-- 1 root root 7275140 Dec  6  2023 archive.tar.gz
drwxr-xr-x 2 root root    4096 May 15  2020 zpoolexport/
```
Проверим, возможно ли импортировать данный каталог в пул:
```
root@ubuntuserver:/home/user# zpool import -d zpoolexport/
   pool: otus
     id: 6554193320433390805
  state: ONLINE
status: Some supported features are not enabled on the pool.
        (Note that they may be intentionally disabled if the
        'compatibility' property is set.)
 action: The pool can be imported using its name or numeric identifier, though
        some features will not be available without an explicit 'zpool upgrade'.
 config:

        otus                              ONLINE
          mirror-0                        ONLINE
            /home/user/zpoolexport/filea  ONLINE
            /home/user/zpoolexport/fileb  ONLINE
```
Сделаем импорт данного пула к нам в ОС:
```
root@ubuntuserver:/home/user# zpool import -d zpoolexport/ otus
root@ubuntuserver:/home/user# zpool status
  pool: otus
 state: ONLINE
status: Some supported and requested features are not enabled on the pool.
        The pool can still be used, but some features are unavailable.
action: Enable all features using 'zpool upgrade'. Once this is done,
        the pool may no longer be accessible by software that does not support
        the features. See zpool-features(7) for details.
config:

        NAME                              STATE     READ WRITE CKSUM
        otus                              ONLINE       0     0     0
          mirror-0                        ONLINE       0     0     0
            /home/user/zpoolexport/filea  ONLINE       0     0     0
            /home/user/zpoolexport/fileb  ONLINE       0     0     0
```
Определим настройки пула
```
root@ubuntuserver:/home/user# zpool get all otus
NAME  PROPERTY                       VALUE                          SOURCE
otus  size                           480M                           -
otus  capacity                       0%                             -
otus  altroot                        -                              default
otus  health                         ONLINE                         -
otus  guid                           6554193320433390805            -
otus  version                        -                              default
otus  bootfs                         -                              default
otus  delegation                     on                             default
otus  autoreplace                    off                            default
otus  cachefile                      -                              default
otus  failmode                       wait                           default
otus  listsnapshots                  off                            default
otus  autoexpand                     off                            default
otus  dedupratio                     1.00x                          -
otus  free                           478M                           -
otus  allocated                      2.09M                          -
otus  readonly                       off                            -
otus  ashift                         0                              default
otus  comment                        -                              default
otus  expandsize                     -                              -
otus  freeing                        0                              -
otus  fragmentation                  0%                             -
otus  leaked                         0                              -
otus  multihost                      off                            default
otus  checkpoint                     -                              -
otus  load_guid                      18388097218039533232           -
otus  autotrim                       off                            default
otus  compatibility                  off                            default
otus  bcloneused                     0                              -
otus  bclonesaved                    0                              -
otus  bcloneratio                    1.00x                          -
otus  feature@async_destroy          enabled                        local
otus  feature@empty_bpobj            active                         local
otus  feature@lz4_compress           active                         local
otus  feature@multi_vdev_crash_dump  enabled                        local
otus  feature@spacemap_histogram     active                         local
otus  feature@enabled_txg            active                         local
otus  feature@hole_birth             active                         local
otus  feature@extensible_dataset     active                         local
otus  feature@embedded_data          active                         local
otus  feature@bookmarks              enabled                        local
otus  feature@filesystem_limits      enabled                        local
otus  feature@large_blocks           enabled                        local
otus  feature@large_dnode            enabled                        local
otus  feature@sha512                 enabled                        local
otus  feature@skein                  enabled                        local
otus  feature@edonr                  enabled                        local
otus  feature@userobj_accounting     active                         local
otus  feature@encryption             enabled                        local
otus  feature@project_quota          active                         local
otus  feature@device_removal         enabled                        local
otus  feature@obsolete_counts        enabled                        local
otus  feature@zpool_checkpoint       enabled                        local
otus  feature@spacemap_v2            active                         local
otus  feature@allocation_classes     enabled                        local
otus  feature@resilver_defer         enabled                        local
otus  feature@bookmark_v2            enabled                        local
otus  feature@redaction_bookmarks    disabled                       local
otus  feature@redacted_datasets      disabled                       local
otus  feature@bookmark_written       disabled                       local
otus  feature@log_spacemap           disabled                       local
otus  feature@livelist               disabled                       local
otus  feature@device_rebuild         disabled                       local
otus  feature@zstd_compress          disabled                       local
otus  feature@draid                  disabled                       local
otus  feature@zilsaxattr             disabled                       local
otus  feature@head_errlog            disabled                       local
otus  feature@blake3                 disabled                       local
otus  feature@block_cloning          disabled                       local
otus  feature@vdev_zaps_v2           disabled                       local
```
C помощью команды grep можно уточнить конкретный параметр, например:
Размер: 
```
root@ubuntuserver:/home/user# zfs get available otus
NAME  PROPERTY   VALUE  SOURCE
otus  available  350M   -
```
Тип: 
```
root@ubuntuserver:/home/user# zfs get readonly otus
NAME  PROPERTY  VALUE   SOURCE
otus  readonly  off     default
```

Значение recordsize: 
```
root@ubuntuserver:/home/user# zfs get recordsize otus
NAME  PROPERTY    VALUE    SOURCE
otus  recordsize  128K     local
```

Тип сжатия (или параметр отключения)
```
root@ubuntuserver:/home/user# zfs get compression otus
NAME  PROPERTY     VALUE           SOURCE
otus  compression  zle             local
```

Тип контрольной суммы: 
```
root@ubuntuserver:/home/user# zfs get checksum otus
NAME  PROPERTY  VALUE      SOURCE
otus  checksum  sha256     local
```

<h3>Работа со снапшотом, поиск сообщения от преподавателя</h3>
Скачаем файл, указанный в задании:

```
root@ubuntuserver:/home/user# wget -O otus_task2.file --no-check-certificate https://drive.usercontent.google.com/download?id=1wgxjih8YZ-cqLqaZVa0lA3h3Y029c3oI&export=download
```

Восстановим файловую систему из снапшота:  
```
root@ubuntuserver:/home/user# zfs receive otus/test@today < otus_task2.file
```

Ищем файл с именем “secret_message”:
```
root@ubuntuserver:~# find /otus/test -name "secret_message"
/otus/test/task1/file_mess/secret_message
```

Смотрим содержимое найденного файла:
```
root@ubuntuserver:~# cat /otus/test/task1/file_mess/secret_message
https://otus.ru/lessons/linux-hl/
```

видим ссылку на курс OTUS.
  
Задание выполнено.






















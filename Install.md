## Установка программы Connector

### 1. ALT (АльтЛинукс)
Актуальная версия пакета всегда доступна в официальном стабильном репозитории p8:

    $ su -
    # apt-get update; apt-get install connector

### 2. Linux Mint & Ubuntu
Для оптимальной работы приложения необходимо установить следующие пакеты:
* libgtk-3-0 (версия 3.10 и выше)
* python3 (>=3.2)
* python3-gi (>=3.2)
* remmina (>=1.0)
* freerdp-x11 (>=1.2.0) (для Ubuntu14/Mint17), freerdp2-x11 (Ubuntu18/Mint19)
* vncviewer
* python3-keyring

Все данные программы можно установить либо в _Менеджере пакетов Synaptic_, либо через командную строку:

    sudo apt-get update
    sudo apt-get install libgtk-3-0 python3 python3-gi remmina vncviewer python3-keyring

#### FreeRDP 
Рекомендуется установить свежую версию из исходников (на сентябрь 2017 года в репозиториях Ubuntu версия FreeRDP 1.1.0, которая не рекомендуется для использования в Connector). Установка подробно описана [здесь](https://github.com/FreeRDP/FreeRDP/wiki/Compilation).

Также Вы можете установить уже собранный пакет (версия 1.2.4, i386), который можно скачать [здесь](http://git.myconnector.ru/raw/master/deb/freerdp-x11_1.2.4-1_i386.deb).

Не обязательными, но необходимыми для полного функционала программы являются:
* Citrix Receiver (icaclient) - скачать можно здесь - [www.citrix.ru](https://www.citrix.ru/downloads/citrix-receiver/linux/receiver-for-linux-latest.html)
* VMware Horizon Client (vmware-view)  - [my.vmware.com](https://my.vmware.com/web/vmware/details?downloadGroup=CART17Q1_LIN32_440&productId=578&rPId=15158)

После этого можно устанавливать Connector. 
Готовый бинарный пакет для установки можно скачать [ЗДЕСЬ](http://get.myconnector.ru). Также можно собственноручно собрать пакет по [инструкции](http://git.myconnector.ru/blob/master/deb/README.md) или установить напрямую из исходников с помощью утилиты [make](https://github.com/ekorneechev/Connector/install#3-make).

### 3. make
После установки всех зависимостей (для mint/ubuntu - см. выше, для alt - указаны в [spec-файле](https://github.com/ekorneechev/Connector/blob/master/rpm/connector.spec#L14) в секциях requires):

    git clone https://github.com/ekorneechev/Connector
    cd Connector
    git checkout <release> # по умолчанию 'master', список релизов: `git tag -l`
    sudo make install
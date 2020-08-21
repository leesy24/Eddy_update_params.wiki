### Eddy에서...<br>
On Eddy...<br>

### 아래 링크에서 파일 다운로드한다.<br>
* https://github.com/leesy24/Eddy_update_params/archive/master.zip

### 아래 파일들을 Eddy의 /flash 디렉토리에 복사한다.<br>
Copy the following files to /flash directory on Eddy.<br>

```
# ls -al
...           
-rwxr-xr-x    1 root     root          631 Jul  9 06:05 mount_usb.sh
-rwxr-xr-x    1 root     root          738 Jul  9 06:05 update_params.sh
...
```

### 시작 스크립트에 update_params.sh 와 & 를 추가한다. (예. ttySerial.sh)<br>
Add update_params.sh with & on start script(ex. ttySerial.sh)<br>

```
#! /bin/sh

## This file:  /flash/ttySerial.sh
## 
## USE from :  /etc/init.d/S50ttySerial
##
## --------------------------------------------

ip address add 10.0.0.223/16 dev eth0
## ---(USE for DPS2590 IP with 192.168.0.223)-- ##
sleep 1

/flash/update_params.sh &

while true; do
...
```

### set_params.sh 파일을 USB 메모리에 복사한다.<br>
### Eddy에 설정하려는 값을 아래 내용과 같은 형태로 USB 메모리의 set_params.sh 파일을 수정한다.<br>

```
#! /bin/sh

## The name setting must be set here only once.
def name DEVICE_NAME

def ip 192.168.0.223
...
```

### set_params.sh 파일을 수정시 주의및 참고 사항
(주의) name 설정은 처음에 한번만 설정하여야 합니다.<br>
(Caution) The name setting must be set first and only once.<br>
(참고) "def save" 명령은 상위 스크립트에서 실행하므로 입력하지 않아도 됩니다.<br>
(Ref.) "def save" command is executed by the parent script, so you do not need to enter it.<br>
(참고) def 명령 이용방법
* [How to use def command](https://github.com/leesy24/Eddy-S4M_v2.5_filesystem/wiki/How-to-use-def-command)<br>


### USB 메모리를 Eddy에 장착한다.

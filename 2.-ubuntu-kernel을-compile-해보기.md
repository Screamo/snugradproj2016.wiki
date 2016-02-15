#1. kernel.org(The Linux Kernel Archives)에서 Linux-4.4.1.tar.xz (Latest Stable Kernel)을 다운로드한다.

#2. Terminal에서 명령어를 이용하여 압축해제한다.
* ncurses가 없어서 에러가 나는 경우, 아래 명령어를 입력한다.

    `sudo apt-get install build-essential`
    `sudo apt-get install libncurses5-dev`
    `sudo apt-get install libncursesw5-dev` #한글 출력을 위한 라이브러리

#3. (configuration) make menuconfig 명령어를 입력하고, ncurses를 이용하여 .config파일을 save한다.

#4. (permission access) sudo su 명령어를 입력하여 root 권한으로 접근한다.

#5. (compile) 다음 명령어를 이용한다.

    `make`
    `make modules`
    `make modules_install`
    `make install`
    `reboot`

* openssl이 없어서 에러가 나는 경우, 아래 명령어를 입력한다.

    `sudo atp-get install libssl-dev`

#6. uname -r 명령어를 이용해 커널이 잘 설치되었는지 확인한다.
>참고사이트 : http://www.thegeekstuff.com/2013/06/compile-linux-kernel/)
  
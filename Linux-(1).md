# 리눅스 실습
1. virtural box 설치 (windows) - D드라이브
2. iso 파일 받기(centOS) - D드라이브
3. virtual box에서 새로 만들기
   1. 이름 - 아무거나
   2. Machine Folder - D드라이브
   3. 종류 - Linux
   4. 버전 - Red hat 64bit
   5. 메모리 - 2048
   6. 계속 다음 or 만들기
4. 설정
   1. 저장소 - 컨트롤러 IDE - iso 파일
   2. 네트워크 - 어댑터에 브리지
5. 시작
   1. skip
   2. 오류나면 re-install
   3. 계속 다음
   4. root password 지정
   5. 계속 다음
6. DHCP 주소 설정
   1. vi /etc/sysconfig/network-scripts/ifcfg-eth0
   2. i
   3. ONBOOT=yes 로 변경
   4. esc -> :qw
   5. service network restart
   6. ip 확인 - ifconfig
7. virtualbox 끄기
8. cmd
   1. linux 설치한 폴더로 이동
   2. VBoxManage list vms
   3. start VBoxManage startvm 이름 --type headless
9. 연결 확인 - ping 확인된ip
   * 연결이 없을 경우
      1. virtual box에서 vi /etc/sysconfig/iptales
      2. A INPUT -m state ~~ 앞에 커서 두고 vvp?하면 한 줄 복사
      3. i
      4. 80으로 바꾸기
      5. esc -> :qw
      6. /etc/init.d/iptables stop
      7. /etc/init.d/iptables start
      8. /etc/init.d/iptables status
      9. netstat -tnlp 했는데 80이 안뜸 : 포트나 게이트웨이 등 확인
   * gateway 설정 문제일 수 도 있음
10. mobaXterm
   * ssh -p 포트 username@ip주소
# LINUX 명령어
* pwd : 현재 디렉토리
* cd
  * 위치 이동
  * cd ~ : home 디렉토리로 이동
* touch test
  * 간단하게 test 파일 생성
  * 파일의 시간을 변경하고 싶을 때, 많이 씀
* mkdir ./test2
  * 현재 위치에 test2 디렉토리 만들기
  * mkdir -p test3/test : test3에 test 디렉토리 만들기
* ls
  * 목록 보기
  * ls -l : 상세보기
  * ls -la (ll) : 상세보기 (숨긴 파일도 모두)
* 권한
  * 첫 자리
    * - : 파일이라는 것
    * d : directory라는 것
  * r : read : 4
  * w : write : 2
  * x : 실행 : 1
  * 소유자, 그룹, 방문자 순서로 rwx 단위로 각각의 권한 표시
    * ex) -rwxr--r-- : 파일이며, 소유자는 rwx, 그룹은 r, 방문자는 r 권한을 가짐
* cp
  * copy
  * cp -R : 안에 담긴거까지 다 복사
* mv ./test ./tt
  * move
  * test를 tt로 이름 변경
  * mv tt ./test2 : tt를 test2로 이동 (복사X)
* 명령어 --help : 도움말 보기
* rm
  * remove
  * rm -r ./test2 : 디렉토리 삭제 -> y 
  * rm -rf ./test3 : 묻지 않고 디렉토리 삭제
* cat test
  * test 파일 읽기 (없으면 안돼)
  * cat > test : test 파일 읽으면서 입력
  * ctrl+c : 저장 후 나오기
  * cat test test2 : 두 파일이 동시에 합쳐져서 읽기
  * cat test > test2 : test 내용을 test2에 복사 (test2 내용 없어짐)
  * cat test >> test2 : test 내용을 test2에 복사 (test2 내용 안 없어지고 밑에 붙여서)
* alias
  * 명령어에 별명을 붙인 목록
  * alias cc="clear" : clear를 cc 별명을 붙임
  * unalias cc : cc 별명을 삭제
* vi
  * vi test : 만들어진 test 파일 수정 가능
  * i : 해당 줄에서 입력
  * esc -> :wq : 저장 및 종료
  * :q! : 강제종료 (저장x)
  * o : 한 줄 띄고 입력
  * v : 줄 선택
  * y : 복사
  * p : 붙여넣기
  * :set number : 줄 수를 볼 수 있음
  * yy : 한 줄 복사
  * 숫자yy : 숫자만큼 복사 가능
  * r -> 글자 : 한 글자만 '글자'로 수정
  * :?문자열 : 특정 문자열을 찾고싶을 때
    * n : 문자열 아래로 찾기
    * shift + n : 문자열 위로 찾기
  * dd : 한 줄 삭제
  * 숫자dd : 숫자만큼 줄 삭제
  * :u : undo
  * ctrl + r : redo
* user 생성
  * useradd 이름
  * ll /home : 내가 만든 user 디렉토리가 있음
  * passwd 이름 : user 비밀번호 생성
  * su 이름 : user로 이동
  * su : root로 이동
* user 계정과 디렉토리 삭제
  * userdel -rf 이름
* 권한 변경
  * chmod 700 ./test
  * chmod 500 ./test
  * chmod 600 ./test : 4+2(r+w) : root에 r, w 권한 주기
    * 그러면 user 권한으로 이동하면 test 파일에 접근 불가능 (권한이 없으니까)
  * chown 이름. test
    * test의 소유자 변경
    * chown 사용자.그룹 test : 사용자와 그룹 변경
# 설치
* yum install vim : vim 설치
# vim
* vim ./dir : dir폴더의 폴더, 파일 목록을 볼 수 있음
* vim 파일명 : 파일 내용 수정 가능
* alias vi="vim" : vim의 별명 vi로 설정
# 보안 설정
## ssh
* well known port : 22
* vi /etc/ssh/sshd_config
  * port 주석 처리 빼고, 22를 바꾸기
* vi /etc/sysconfig/iptables
  * 22번 port를 위와 같이 바꾸기
* service sshd restart : ssh데몬 재시작
* service iptables restart : 재시작
## root
* vi /etc/ssh/sshd_config
  * PermitRootLogin no로 설정하면 root로 바로 접근 불가능 ==> user로 접속해서 su로 root 접속 가능
  * 적용하려면 restart 필요
# 파일 찾기
* whereis 파일명
* find / -name 파일명 : root 밑에서 tomcat이라는 이름을 가진 파일 찾기
# log 확인
* tail -f 파일명 : 파일에 뭔가 쓰여질 때 마다 로그 확인
# 마운트
* df -h : 마운트된거 보여줌
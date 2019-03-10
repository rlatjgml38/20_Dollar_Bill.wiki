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
      9. netstat -tnlp 했는데 80이 안뜸
   * gateway 설정 문제일 수 도 있음
# LINUX 명령어
* pwd : 현재 디렉토리
* cd
  * 위치 이동
  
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
  * r : read
  * w : write
  * x : 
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
  * 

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
9. 연결 확인 - ping 확인된 ip
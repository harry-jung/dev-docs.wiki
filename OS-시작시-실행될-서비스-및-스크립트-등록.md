### For Cent OS

### 시작 서비스 등록
* 서비스로 등록하면 OS 시작/종료시 서비스도 함께 관리해준다.
* 기본 활성 level 3,4,5
```
chkconfig --list  //구동 level별 등록 서비스 확인
chkconfig --add [서비스명]

ex)
chkconfig --add nginx  // 신규 서비스 등록시
chkconfig --level 3 nginx on // 등록된 서비스 level 별 상태 변경 필요시 ( options : on / off )
```
### 시작 스크립트 등록
* /etc/rc.d/rc.local 페이지 하단에 해당 스크립트를 추가한다.
* 내부적으로 level별 init 에서 rc.local 파일이 최하단에 포함됨

```
ex)
cd /usr/local/zookeeper;sudo bin/zkServer.sh start
cd /usr/local/kafka;nohup sudo bin/kafka-server-start.sh config/server.properties &
cd /usr/local/hadoop;sbin/start-dfs.sh

// 특정 유저로 프로세스 시작 필요시
su - ec2-user -c 'cd ~/hornet-beta-bf;ruby script/start.sh beta' 
su - ec2-user -c 'cd ~/hornet-worker-prod-bf;ruby script/start.sh worker-prod'
su - ec2-user -c 'cd ~/maui-console;./script/rails-restart.sh'
```
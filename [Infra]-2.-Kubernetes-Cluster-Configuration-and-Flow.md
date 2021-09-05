### 쿠버네티스 클러스터 구성도
![image](https://user-images.githubusercontent.com/86943561/131343093-a9fd4bcf-f5e6-45fb-935d-97cb34782961.png)
control plane은 worker node들을 관리하는 주체로써 클러스터에 관한 전반적인 결정을 하며 이벤트를 감지하고 반응하는 역할을 하며 
API server, scheduler, controller manager, etcd로 구성
- API server는 REST API 요청을 처리하고 쿠버네티스 클러스터를 구성하는 각 컴포넌트와 통신을 담당
- scheduler는 각 node의 리소스 상태를 파악하여 pod가 배치될 적절한 node를 선택해 주는 역할
- controller manager는 쿠버네티스 클러스터 상태를 감시하고 설정한 상태로 유지하는 역할 
- etcd는 API server가 접근하여 클러스터의 모든 데이터를 보관하는 key-value 저장소 역할
worker node은 할당된 task를 요청대로 수행하는 시스템으로써 컨테이너 간의 서비스에 필요한 전반적인 작업을 master node와 통신하며 수행하고 
pod, kubelet, cAdvisor, proxy로 구성
- kubelet은 각 node에서 실행되며 control plane의 API server와 통신을 담당하고 노드에서 동작하는 pod들을 관리
- proxy는 각 node에서 실행되는 네트워크 proxy로 pod들의 통신을 지원
- cAdvisor은 node에 대한 정보와 pod에 관한 지표들을 수집하여 kubelet에게 전달
- pod는 컨테이너의 그룹으로 한 개 또는 여러 개의 컨테이너를 포함하는 쿠버네티스의 작업 단위

### 쿠버네티스에서 컨테이너 동작 Flow
![image](https://user-images.githubusercontent.com/86943561/129004514-91e8b0e7-621e-42b7-a0fd-5044f130053b.png)
1. dockerfile을 작성하여 docker build 명령어로 image를 생성한 후 docker push 명령어 입력
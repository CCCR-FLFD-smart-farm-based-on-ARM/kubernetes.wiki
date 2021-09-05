### K9s
- Kubernetes 클러스터와 상호 작용하는 터미널 기반 UI
- 배포된 애플리케이션을 보다 쉽게 ​​탐색, 관찰 및 관리
- Kubernetes 클러스터에서 실행 중인 리소스의 실시간 활동을 추적
- 포드, 컨테이너 및 노드와 같은 리소스와 관련된 실시간 메트릭을 추적

### Metric Server Install
- k9s에서 k8s cluster의 metric을 monitoring 하기 위해 metric server 설치
```
wget https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```
- 생성 된 components.yaml 파일 수정 후 create
   - --kubelet-insecure-tls  옵션 추가 : 인증서가 공인 기관에 승인 받지 않아서 안전하지 않기 때문에 보안 적으로 취약하지만 무시하겠다는 의미
```  
...
apiVersion: apps/v1
kind: Deployment
metadata:
  ...
spec:
  ...
  - args:
    - --cert-dir=/tmp
    - --secure-port=443
    - --kubelet-preferred-address-types=InternalIP,ExternalIP,Hostname
    - --kubelet-use-node-status-port
    - --metric-resolution=15s
    - --kubelet-insecure-tls
...
```
```
kubectl create -f components.yaml
```

### K9s Install
```
cd /usr/local/bin
sudo wget https://github.com/derailed/k9s/releases/download/v0.24.15/k9s_Linux_x86_64.tar.gz
k9s
```
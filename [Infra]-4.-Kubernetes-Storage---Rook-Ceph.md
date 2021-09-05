### 동적 볼륨 프로비저닝 
- 스토리지 기능 및 분류 정보를 담고 있는 스토리지 클래스(Storage Class) 정의
- 개발자가 PVC를 요청하면 스토리지 클래스 리소스에 의해 PV가 자동 프로비저닝

**rook ceph 환경 구성 →** [https://rook.io/](https://rook.io/)
- rook은 분산 스토리지 시스템을 self-managing, self-scaling, self-healing storage service로 전환하며 스토리지 관리자의 작업을 자동화한다.
- 사전 준비사항: 가상 머신 마다 10G 하드 디스크 추가 (control1, node1, node2, node3)
- control1에서 실행
```
git clone --single-branch --branch release-1.6 https://github.com/rook/rook
cd rook/cluster/examples/kubernetes/ceph/
kubectl create -f crds.yaml -f common.yaml -f operator.yaml
kubectl create -f cluster.yaml
```

**Ceph 스토리지의 스토리지 클래스 생성**
```
cd ~/rook/cluster/examples/kubernetes/ceph
kubectl create -f csi/rbd/storageclass.yaml
kubectl create -f csi/cephfs/storageclass.yaml
kubectl create -f filesystem.yaml
```
- defalut StorageClass 설정
kubectl patch storageclasses.storage.k8s.io rook-ceph-block -p '{"metadata": {"annotations": {"storageclass.kubernetes.io/is-default-class": "true"}}}'

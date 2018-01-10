# 目标 #
启动k8s master
# 说明 #
我们使用staticPod启动k8s master 的全部组件 

## 部署 ##
创建kube-master.yaml，并放到“/etc/kubernetes/kubelet.d/”
```
apiVersion: v1
kind: Pod
metadata:
  name: kube-master
  namespace: kube-system
  labels:
    name: kube-master
spec:
  restartPolicy: Always
  hostNetwork: true
  containers:
  - name: kube-apiserver
    image: hub.k8s.com/google-containers/kube-apiserver:v1.9.0
    command:
    - 'kube-apiserver'
    - '--bind-address=0.0.0.0'
    - '--insecure-bind-address=0.0.0.0'
    - '--secure-port=443'
    - '--insecure-port=8080'
    - '--apiserver-count=3'
    - '--service-cluster-ip-range=10.254.0.0/16'
    - '--client-ca-file=/opt/kubernetes/pki/ca.pem'
    - '--service-account-key-file=/opt/kubernetes/pki/ca-key.pem'
    - '--tls-ca-file=/opt/kubernetes/pki/ca.pem'
    - '--tls-cert-file=/opt/kubernetes/pki/kubernetes.pem'
    - '--tls-private-key-file=/opt/kubernetes/pki/kubernetes-key.pem'
    - '--kubelet-certificate-authority=/opt/kubernetes/pki/ca.pem'
    - '--kubelet-client-certificate=/opt/kubernetes/pki/kubernetes.pem'
    - '--kubelet-client-key=/opt/kubernetes/pki/kubernetes-key.pem'
    - '--kubelet-https=true'
    - '--admission-control=NamespaceLifecycle,LimitRanger,ServiceAccount,PersistentVolumeLabel,DefaultStorageClass,ResourceQuota,DefaultTolerationSeconds'
    - '--advertise-address=10.10.1.21'
    - '--authorization-mode=RBAC,Node'
    - '--allow-privileged=true'
    - '--etcd-servers=http://etcd1.k8s.com:2379,http://etcd2.k8s.com:2379,http://etcd3.k8s.com'
    securityContext:
      privileged: true
    livenessProbe:
      httpGet:
        scheme: HTTP
        host: 127.0.0.1
        port: 8080
        path: /healthz
      initialDelaySeconds: 15
      timeoutSeconds: 15
    ports:
    - name: http
      containerPort: 8080
      protocol: TCP
    - name: https
      containerPort: 443
      protocol: TCP
    volumeMounts:
    - name: pki
      mountPath: /opt/kubernetes/pki/
      readOnly: false
  - name: kube-controller-manager
    image: hub.k8s.com/google-containers/kube-controller-manager:v1.9.0
    command:
    - 'kube-controller-manager'
    - '--address=0.0.0.0'
    - '--cluster-cidr=10.254.0.0/16 '
    - '--master=http://127.0.0.1:8080'
    - '--leader-elect=true'
    - '--root-ca-file=/opt/kubernetes/pki/ca.pem'
    - '--service-account-private-key-file=/opt/kubernetes/pki/ca-key.pem'
    - '--cluster-signing-cert-file=/opt/kubernetes/pki/ca.pem'
    - '--cluster-signing-key-file=/opt/kubernetes/pki/ca-key.pem'
    - '--logtostderr=true'
    - '--v=1'
    securityContext:
      privileged: false
    livenessProbe:
      httpGet:
        scheme: HTTP
        host: 127.0.0.1
        port: 10252
        path: /healthz
        initialDelaySeconds: 15
        timeoutSeconds: 15
    ports:
    - containerPort: 10252
      protocol: TCP
    volumeMounts:
    - name: pki
      mountPath: /opt/kubernetes/pki/
      readOnly: true
  - name: kube-scheduler
    image: hub.k8s.com/google-containers/kube-scheduler:v1.9.0
    command:
    - 'kube-scheduler'
    - '--address=0.0.0.0'
    - '--leader-elect=true'
    - '--master=http://127.0.0.1:8080'
    - '--logtostderr=true'
    - '--v=1'
    securityContext:
      privileged: false
    livenessProbe:
      httpGet:
        scheme: HTTP
        host: 127.0.0.1
        port: 10251
        path: /healthz
        initialDelaySeconds: 15
        timeoutSeconds: 15
    ports:
    - containerPort: 10251
      protocol: TCP
  volumes:
  - name: pki
    hostPath:
      path: /etc/kubernetes/pki/
```
重启kubelet
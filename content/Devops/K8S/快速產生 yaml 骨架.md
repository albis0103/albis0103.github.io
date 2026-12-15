產生名為 `app`的 Deployment 輸出格式 `yaml`，但不在真的 Cluster 內建立資源

```bash
kubectl create deploy app --image=nginx --dry-run=client -o yaml
# edit deploy.yaml
kubectl apply -f deploy.yaml
```

##### note: `--dry-run=client`
- `client`：只在本機，不呼叫 API Server
- `server`：請求會送到 API server，經過 Validation 跟 admission，但不寫入 etcd

輸出內容
```yaml
apiVersion: apps/v1
kind: Deployment
metadata: 
  creationTimestamp: null
  labels: 
    app: app
  name: app
spec: 
  replicas: 1
  selector: 
    matchLables: 
	  app: app
  stategy: {}
  template: 
    metadata: 
      createTimestamp: null
      labels: 
        app: app
    spec: 
      containers: 
      - image: nginx
        name: nginx
        resource: {}
status: {}
```

#### 常用方式
```bash
kubectl create deploy app --image=nginx --replicas=3 --dry-run=client -o yaml
kubectl create pod1 --image=nginx --dry-run=client -o yaml # 產生 pod
kubectl expose deploy app --port=80 --dry-run=client -o yaml # 產生 service
```
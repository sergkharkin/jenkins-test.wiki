Установил k3sup
`curl -sLS https://get.k3sup.dev | sh`
`sudo install k3sup /usr/local/bin/`


Установил k3s на inteliventi.com через k3sup:
`k3sup install --ip 146.19.233.207 --user user`

Установил k3s на besureman.ru через k3sup:
`k3sup install --ip 193.43.147.23 --user user`

Присоединил inteliventi к besureman:
`k3sup join --user user --server-ip 193.43.147.23  --ip 146.19.233.207`

Установил helm на besureman и sergkharkin:
```
curl https://baltocdn.com/helm/signing.asc | sudo apt-key add -
sudo apt-get install apt-transport-https --yes
echo "deb https://baltocdn.com/helm/stable/debian/ all main" | sudo tee /etc/apt/sources.list.d/helm-stable-debian.list
sudo apt-get update
sudo apt-get install helm
```

veselchak@debian:~/belhard-final$ `helm list -A`
```
NAME       	NAMESPACE  	REVISION	UPDATED                                	STATUS  	CHART                	APP VERSION
traefik    	kube-system	1       	2022-08-01 13:23:04.499198587 +0000 UTC	deployed	traefik-10.19.300    	2.6.2      
traefik-crd	kube-system	1       	2022-08-01 13:22:44.342046166 +0000 UTC	deployed	traefik-crd-10.19.300	           
wordpress  	wordpress  	1       	2022-08-01 18:07:17.012071378 +0300 MSK	deployed	wordpress-15.0.11    	6.0.1
```

Создал namespace с именем wordpress:
`k3s kubectl create namespace wordpress`

Вывод на besureman.ru:
`sudo k3s kubectl get namespace`:
```
NAME              STATUS   AGE
default           Active   31h
kube-system       Active   31h
kube-public       Active   31h
kube-node-lease   Active   31h
wordpress         Active   26h
```

Установил helm chart из репозитория bitnami
`helm install wordpress bitnami/wordpress -n wordpress`

`helm list -n wordpress` (на sergkharkin.ru)
```
NAME     	NAMESPACE	REVISION	UPDATED                                	STATUS  	CHART            	APP VERSION
wordpress	wordpress	1       	2022-08-01 18:07:17.012071378 +0300 MSK	deployed	wordpress-15.0.11	6.0.1 
```

`sudo k3s kubectl get pods -n wordpress` (на besureman.ru):
```
NAME                         READY   STATUS    RESTARTS   AGE
wordpress-mariadb-0          1/1     Running   0          26h
wordpress-686f49b956-686ml   1/1     Running   0          26h
```

`k3s kubectl get pods -n wordpress` (на sergkharkin.ru):
```
NAME                         READY   STATUS    RESTARTS   AGE
wordpress-mariadb-0          1/1     Running   0          26h
wordpress-686f49b956-686ml   1/1     Running   0          26h
```

veselchak@debian:~/belhard-final$ `k3s kubectl get pods -A`
```
NAMESPACE     NAME                                      READY   STATUS      RESTARTS      AGE
kube-system   helm-install-traefik-crd-fgnx2            0/1     Completed   0             31h
kube-system   helm-install-traefik-dsmxj                0/1     Completed   2             31h
kube-system   svclb-traefik-aacd59f3-mpcp8              2/2     Running     2 (27h ago)   28h
kube-system   traefik-7cd4fcff68-p2kzx                  1/1     Running     1 (27h ago)   28h
kube-system   coredns-b96499967-zjx2d                   1/1     Running     1 (27h ago)   31h
kube-system   local-path-provisioner-7b7dc8d6f5-qhbvk   1/1     Running     2 (27h ago)   31h
kube-system   metrics-server-668d979685-4qdx6           1/1     Running     2 (27h ago)   31h
kube-system   svclb-traefik-aacd59f3-xld2m              2/2     Running     2             27h
kube-system   svclb-wordpress-31d84060-qn8zt            0/2     Pending     0             26h
kube-system   svclb-wordpress-31d84060-2nc5b            0/2     Pending     0             26h
wordpress     wordpress-mariadb-0                       1/1     Running     0             26h
wordpress     wordpress-686f49b956-686ml                1/1     Running     0             26h
```

`sudo k3s kubectl get pods -n wordpress` (на besureman.ru):

```
k3s kubectl get replicaset -n wordpress
NAME                   DESIRED   CURRENT   READY   AGE
wordpress-686f49b956   1         1         1       3d3h
```

Увеличил количество реплик
`k3s kubectl scale --replicas=2 deployment/wordpress -n wordpress`

`k3s kubectl get replicaset -n wordpress`
```
NAME                   DESIRED   CURRENT   READY   AGE
wordpress-686f49b956   2         2         2       3d3h
```

`k3s kubectl get pods -n wordpress`
```
NAME                         READY   STATUS    RESTARTS      AGE
wordpress-mariadb-0          1/1     Running   0             3d3h
wordpress-686f49b956-686ml   1/1     Running   1 (33h ago)   3d3h
wordpress-686f49b956-6h4mc   1/1     Running   0             41s
```

besureman.ru:
sudo k3s kubectl get all -n wordpress
NAME                             READY   STATUS    RESTARTS       AGE
pod/wordpress-mariadb-0          1/1     Running   1 (2d4h ago)   16d
pod/wordpress-686f49b956-686ml   1/1     Running   17 (13h ago)   16d
pod/wordpress-686f49b956-6h4mc   1/1     Running   16 (13h ago)   13d

NAME                        TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)                      AGE
service/wordpress-mariadb   ClusterIP      10.43.149.151   <none>        3306/TCP                     16d
service/wordpress           LoadBalancer   10.43.106.31    <pending>     80:31518/TCP,443:32457/TCP   16d

NAME                        READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/wordpress   2/2     2            2           16d

NAME                                   DESIRED   CURRENT   READY   AGE
replicaset.apps/wordpress-686f49b956   2         2         2       16d

NAME                                 READY   AGE
statefulset.apps/wordpress-mariadb   1/1     16d

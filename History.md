Установил k3sup
curl -sLS https://get.k3sup.dev | sh
sudo install k3sup /usr/local/bin/


Установил k3s на inteliventi.com через k3sup:
k3sup install --ip 146.19.233.207 --user user

Установил k3s на besureman.ru через k3sup:
k3sup install --ip 193.43.147.23 --user user

Присоединил inteliventi к besureman:
k3sup join --user user --server-ip 193.43.147.23  --ip 146.19.233.207

Установил helm на besureman и sergkharkin:
curl https://baltocdn.com/helm/signing.asc | sudo apt-key add -
sudo apt-get install apt-transport-https --yes
echo "deb https://baltocdn.com/helm/stable/debian/ all main" | sudo tee /etc/apt/sources.list.d/helm-stable-debian.list
sudo apt-get update
sudo apt-get install helm

veselchak@debian:~/belhard-final$ helm list -A
NAME       	NAMESPACE  	REVISION	UPDATED                                	STATUS  	CHART                	APP VERSION
traefik    	kube-system	1       	2022-08-01 13:23:04.499198587 +0000 UTC	deployed	traefik-10.19.300    	2.6.2      
traefik-crd	kube-system	1       	2022-08-01 13:22:44.342046166 +0000 UTC	deployed	traefik-crd-10.19.300	           
wordpress  	wordpress  	1       	2022-08-01 18:07:17.012071378 +0300 MSK	deployed	wordpress-15.0.11    	6.0.1

Создал namespace с именем wordpress:
k3s kubectl create namespace wordpress

Вывод на besureman.ru:
sudo k3s kubectl get namespace:
NAME              STATUS   AGE
default           Active   31h
kube-system       Active   31h
kube-public       Active   31h
kube-node-lease   Active   31h
wordpress         Active   26h

Установил helm chart из репозитория bitnami
helm install wordpress bitnami/wordpress -n wordpress

helm list -n wordpress (на sergkharkin.ru)
NAME     	NAMESPACE	REVISION	UPDATED                                	STATUS  	CHART            	APP VERSION
wordpress	wordpress	1       	2022-08-01 18:07:17.012071378 +0300 MSK	deployed	wordpress-15.0.11	6.0.1 

sudo k3s kubectl get pods -n wordpress (на besureman.ru):
NAME                         READY   STATUS    RESTARTS   AGE
wordpress-mariadb-0          1/1     Running   0          26h
wordpress-686f49b956-686ml   1/1     Running   0          26h

k3s kubectl get pods -n wordpress (на sergkharkin.ru):
NAME                         READY   STATUS    RESTARTS   AGE
wordpress-mariadb-0          1/1     Running   0          26h
wordpress-686f49b956-686ml   1/1     Running   0          26h


sudo k3s kubectl get pods -n wordpress (на besureman.ru):




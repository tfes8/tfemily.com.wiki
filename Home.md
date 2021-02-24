Welcome to the tfemily.com wiki!

Create Database secret:
```
kubectl create secret generic tfemily-db-secret -n tfemily --from-literal='MYSQL_ROOT_PASSWORD=changeme' --from-literal='MYSQL_PASSWORD=changeme' --from-literal='MYSQL_DATABASE=tfemily' --from-literal='MYSQL_USER=tfes8' 
```
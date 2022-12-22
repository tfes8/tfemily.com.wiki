Welcome to the tfemily.com wiki!

Create namespace:
```
kubectl create namespace tfemily
```

Create Database secret:
```
kubectl create secret generic tfemily-db-secret -n tfemily --from-literal='MYSQL_ROOT_PASSWORD=changeme' --from-literal='MYSQL_PASSWORD=changeme' --from-literal='MYSQL_DATABASE=tfemily' --from-literal='MYSQL_USER=tfes8' 
```
Create Twitter secret:
```
kubectl create secret generic tfemily-twitter-secret -n tfemily --from-literal='TWITTER_CONSUMER_KEY=changeme' --from-literal='TWITTER_CONSUMER_SECRET=changeme'
```
Create Discord secret:
```
kubectl create secret generic tfemily-discord-secret -n tfemily --from-literal='DISCORD_TOKEN=changeme'
```
Create TheMovieDatabase secret:
```
kubectl create secret generic tfemily-themoviedb-secret -n tfemily --from-literal='TMDB_API_KEY=changeme'
```
Create Email SMTP secret:
```
kubectl create secret generic tfemily-email-smtp-secret -n tfemily --from-literal='SMTP_HOST=changeme' --from-literal='SMTP_USERNAME=changeme' --from-literal='SMTP_PASSWORD=changeme'
```

Follow directions here to create and setup the ingress controller and cert manager:
https://www.digitalocean.com/community/tutorials/how-to-set-up-an-nginx-ingress-with-cert-manager-on-digitalocean-kubernetes
(Note:  you have to do the workaround (Step 5) to get the cert to be successfully issued)
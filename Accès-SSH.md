Commande pour accéder à la DMZ en SSH 
```
# First ssh session
# Establish tunnels to DMZ Zone
ssh -L 23:[privateIpAddress]:22 -L 8081:[privateIpAddress]:8080 [userName]@[publicIpAddress] -i "[pathToDmzSshKey.pem]"
```

Commande pour accéder au server applicatif en SSH
```
# Second ssh session
# Establish connection to the application server in the private subnet
ssh [userName]@localhost -p 23 -i "[pathToApplicationServerSshKey.pem]"
```

WARNING : Il est important de noter que pour utiliser les clés SSH il faut restreindre leur accès uniquement à votre utilisateur puisque ces clés sont des clés privées.
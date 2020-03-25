## Faire tourner l'exemple Android

- https://github.com/mavlink/MAVSDK-Java/tree/master/examples/android-client.
- Lancer QGroundControl
- Lancer l'image headless de gazebo (comme pour l'exemple Java jusqu'ici)
- Pour le serveur `mavsdk_server`, il y a 2 possibilités : 
     1. Faire tourner le serveur sur le téléphone (ce qu'on devra faire à terme j'imagine), pour cela il 
        faudra s'assurer d'avoir Le simulateur en arm64 et un telephone arm64 
     2. Faire tourner le serveur sur sa machine, pour cela, il faut changer quelques lignes de code dans 
        l'exemple :  
              - https://github.com/mavlink/MAVSDK-Java/blob/master/examples/android-client/app/src/main/java/io/mavsdk/androidclient/MapsActivity.java#L45 où à la place de BACKEND_IP_ADDRESS, il 
                faut mettre l'addresse IP de sa propre machine

              - Mettre en commentaire ces lignes https://github.com/mavlink/MAVSDK-Java/blob/master/examples/android-client/app/src/main/java/io/mavsdk/androidclient/MapsActivity.java#L91-L94


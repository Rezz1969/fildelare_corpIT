# Uppgift 2 - Vagrant
 
Med hjälp av Visual Studio Code (VS Code) ska vi spinna upp våra VMS:
 
     - 1 server
     - 2 klienter
 
 ------------------
 
Laddar ner VS Code:

![vs-code](Screenshots/vs_code.png)     

- öppnar programmet och hämtar foldern "fildelare_corpIT"
 
     - skapar directory (mapp) Vagrant
 
     - skapar vagrantfile där vi konfigurerar serverns hostname (nfs-server-iac) med tillhörande ip-nummer (192.168.56.10)     samt våra klienters hostname (nfs-client1-iac & nfs-client2-iac) och tillhörande ip-nummer (192.168.56.50 / 192.168.56.6    0)
 
     - kör vagrant up och väntar tills programmet jobbat klart
 
     - skriver "vagrant status" för att se att samtliga nfs körs


# Uppgift 2 - Vagrant
 
Med hjälp av Visual Studio Code (VS Code) ska vi spinna upp våra VMS:
 
    - 1 server
    - 2 klienter
 
 ------------------
 
    - Laddar ner VS Code:

![vs-code](Screenshots/vs_code.png)     

    - öppnar programmet och hämtar foldern "fildelare_corpIT":

![vs-code-2](Screenshots/vs_code_2.png)
 
    - skapar directory (mapp) Vagrant
 
    - skapar vagrantfile där vi konfigurerar serverns hostname (nfs-server-iac) med tillhörande ip-nummer (192.168.56.10) samt våra klienters hostname (nfs-client1-iac & nfs-client2-iac) och tillhörande ip-nummer (192.168.56.50 / 192.168.56.60) (Konfigurationen finns i sin helhet under mappen "vagrant" och heter "Vagrantfile")

     - öppnar en ny terminal:

![terminal](Screenshots/terminal.png)

    - där väljer vi att använda Git Bash:

![git_bash_terminal](Screenshots/git_bash_terminal.png)      

    - kör vagrant up och väntar tills programmet jobbat klart

![vagrant_up](Screenshots/vagrant_up1.png)
![vagrant_up](Screenshots/vagrant_up2.png)
 
    - skriver "vagrant status" för att se att samtliga nfs körs

![vagrant_status](Screenshots/vagrant_status.png)

    - vi testar och ssh:ar NFS-servern:

![ssh](Screenshots/vagrant_ssh.ping)

    - testar och ping:ar både NFS-servern samt client1 & client2:

![ping_server](Screenshots/ping_server.png)
![ping_client](Screenshots/ping_client.png)

    - Kan stoppa ping med Ctrl + c eller pausa med Ctrl + z (jobbar fortfarande i bakgrunden)



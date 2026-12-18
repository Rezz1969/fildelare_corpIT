# fildelare_corpIT

Inlämningsuppgift Linux2

## Syfte

Syftet med denna uppgift är att skapa en VM som ska agera NFS-server samt två andra VM som ska agera klienter.

Dessa VM ska kunna kommunicera med varandra och ha en gemensam folder. Vi ska efter konfigurationer av olika slag och med
hjälp av olika program, se till att filer och mappar som skapas i shared folder ska tilldelas samtliga VM och är synkade i samtliga system.

Här nedan ser vi hur vi klonar en VM (OracleLinuxDB26) till NFS-servern (nfs_fildelare_rb):

![clonar VM](Screenshots/cloning.png)

På samma sätt klonar vi 2 st. VM till våra klienter, nfs_fildelare_client1 & nfs_fildelare_client2

Här nedan ser vi listan på samtliga VMs:

![listan på VMs](Screenshots/list_vms.png)

Här ser vi listan på VMs som körs:

![listan på running VMs](Screenshots/list_runningvms.png)

Vi startar NFS-servern från localhost:

![Startar VM nfs_server](Screenshots/startvm_nfs_server.png)

Vi startar även VM för client1 och client2:

![Startar VM client1](Screenshots/startvm_client1.png)

![Startar VM client2](Screenshots/startvm_client2.png)

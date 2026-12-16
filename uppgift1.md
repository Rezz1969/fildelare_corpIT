# Uppgift 1 - NFS-server & Linuxklienter

Har gjort följande steg för att skapa en NFS-server och två klienter:

    - clonade en befintlig VM (OracleLinuxDB26) och döpte om den till nfs_fildelare_rb

        vbox clonevm OracleLinuxDB26 --name nfs_fildelare_rb --register
        (alias vbox=VBoxManage   ---------> använder vbox istället för att skriva VBoxManage varje gång)

    - avinstallerade podman ps för att skapa mer utrymme och justerade minnes- och grafikstorlek

        podman system prune -a --volumes -f
        vbox modifyvm nfs_fildelare_rb --memory 1024 --cpus 1 --vram 16
        vbox modifyvm nfs_fildelare_rb --graphicscontroller vmsvga --accelerate3d off

    - clonade två nya VM, nfs_fildelare_client1 och nfs_fildelare_client2 från nfs_fildelare_rb (samma minne och storlek)

        vbox clonevm nfs_fildelare_rb --name nfs_fildelare_client1
        vbox clonevm nfs_fildelare_rb --name nfs_fildelare_client2

    - satte regler för NFS-servern och registrerade klienternas ip-nummer samt skapade mapp för att kunna dela data mellan NSF-servern och klienterna

    - gav behörigheter till klienterna och registrerade NFS-serverns ip-nummer för att kunna komma åt den delade mappen

    - testade och skapade mappar och filer i olika VMs för att se till att dessa skapas automatiskt hos de andra VMs shared folder     

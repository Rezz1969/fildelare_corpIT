# Uppgift 1 - NFS-server & Linuxklienter

Har gjort följande steg för att skapa en NFS-server och två klienter:

- clonade en befintlig VM (OracleLinuxDB26) och döpte om den till nfs_fildelare_rb
- avinstallerade podman ps för att skapa mer utrymme och justerade minnes- och grafikstorlek
- clonade två nya VM, nfs_fildelare_client1 och nfs_fildelare_client2 från nfs_fildelare_rb (samma minne och storlek) 

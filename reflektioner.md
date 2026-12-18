# Reflektioner

## Lärdomar

En bra inlämningsuppgift för att summera det vi har gått igenom under denna kurs. 
Det finns många steg i både uppgift 1 och uppgift 2 men om man följer stegen och gör konfigereringarna korrekt med rätta ip-nummer, kommer allting att fungera!

Viktigt också att när man klonar en befintlig VM, ta bort "podman ps" för att frigöra utrymme samt en minskning av minnet och grafiken.

## Svårigheter

Det gäller att vara observant på vilket ip-nummer tillhör vilken VM. Viktigt att logga in i rätt VM och använda "ip a" för att ta reda på respektive ip-nummer, både själva NFS-servern
och klienterna. Samma sak när man ska sätta upp vagrant_file, där behöver man också vara uppmärksam på att välja rätt ip-nummer för servern och klienterna.

Största problemet skulle vara att man från början har valt för lite utrymme för sin VirtualBox. Har man inte skapat tillräckligt med utrymme tar det extra tid att göra detta i efterhand. 


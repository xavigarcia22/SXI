**Configuració KEA\_DHCP\_SERVER**

**SXI**

Xavi Garcia Ferrando 2 ASIX

![](Aspose.Words.9cc40486-3676-4111-8360-1b1f7193efa0.001.png)

Configurar el ubuntu server de l’escenari com a servidor dhcp amb les adreces de la imatge 172.16.1.0/24 i 10.1.1.0/24.

Configurem el netplan i a cada interficie, establim una ip de la xarxa que volem establir.

![](Aspose.Words.9cc40486-3676-4111-8360-1b1f7193efa0.002.png)

Executem sudo netplan apply i comprovem que ens dona ip.

![](Aspose.Words.9cc40486-3676-4111-8360-1b1f7193efa0.003.png)

Instalem kea mitjançant sudo apt install kea-dhcp4-server.

Una vegada instal·lat el servidor DHCP, es pot configurar, utilitzant l'arxiu situat en la carpeta /etc/kea.

Cada paquet té el seu propi arxiu de configuració i la configuració IPv4 es manté en l'arxiu kea-dhcp4.conf. L'arxiu existent no és pràctic d'administrar, per la qual cosa recolzarem este i ho usarem com a referència. Executem:

*mv kea-dhcp4.conf kea-dhcp4.conf.bak*

Creem el nostre propi i realitzem les configuracions noves. *nano kea-dhcp4.conf*

![](Aspose.Words.9cc40486-3676-4111-8360-1b1f7193efa0.004.png)

![](Aspose.Words.9cc40486-3676-4111-8360-1b1f7193efa0.005.png)

Guardem el fitxer i reiniciem el servici.

sudo systemctl restart kea-dhcp-server sudo systemctl status kea-dhcp-server

![](Aspose.Words.9cc40486-3676-4111-8360-1b1f7193efa0.006.png)

Comprovem que els nostres clients reben ip dins del rango especificat.

- Xarxa 172.16.1.0

![](Aspose.Words.9cc40486-3676-4111-8360-1b1f7193efa0.007.png)

- Xarxa 10.1.1.0

![](Aspose.Words.9cc40486-3676-4111-8360-1b1f7193efa0.008.png)

Els clients han de poder navegar una vegada obtinguen IP, per aixo executem aquest script en el server de ubuntu que enrutara fins al nat fent masqerade.

![](Aspose.Words.9cc40486-3676-4111-8360-1b1f7193efa0.009.png)Ara, afegim una reserva per a un cliente de la xarxa 10.1.1.0, en aquest cas per al client firefox.

Al fitxer kea-dhcp4.conf afegim al final aquesta linia, reservant una adreça ip per al equip de firefox. Especificar mac del equip i xarxa que volem reservar.

![](Aspose.Words.9cc40486-3676-4111-8360-1b1f7193efa0.010.png)

Guardem el fitxer i reiniciem el servici. Comprovem que el servei esta actiu i després obrim el client firefox i comprovem quina ip ens dona.

![](Aspose.Words.9cc40486-3676-4111-8360-1b1f7193efa0.011.png)

**DHCP LEASE FILES (Servidor y Cliente)**

- Linux (ISC DHCP Server): /var/lib/dhcp/dhcpd.leases
- Windows Server: C:\Windows\System32\dhcp\Dhcp.mdb
- Linux (dhclient): /var/lib/dhcp/dhclient.leases /var/lib/dhclient/dhclient.leases
- Windows:

  ipconfig /all

**Información contenida** En servidor:

Dirección IP asignada

Dirección MAC del cliente

Tiempo de inicio/fin de la concesión Hostname del cliente (opcional)

ID del cliente

En cliente:

IP asignada

Servidores DNS

Gateway por defecto

Máscara de subred

Tiempo de lease

Servidor DHCP que respondió

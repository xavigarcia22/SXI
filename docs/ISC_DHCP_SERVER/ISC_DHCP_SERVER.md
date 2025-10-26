**Configuracio Servidor DHCP**

**SXI**

Xavi Garcia Ferrando 2 ASIX

**ISC-DHCP-SERVER**

![](Aspose.Words.37452ff2-1b29-43dd-92ea-6e9ae4919ac6.001.png)

Configurem el nostre servidor amb dos interficies, una amb NAT i altra connecta al switch – Adreça Privada.

Al equip Desktop, la interficie estará connectada al switch – dhcp. Configuració de netplan ubuntu server:

![](Aspose.Words.37452ff2-1b29-43dd-92ea-6e9ae4919ac6.002.png)

Executem sudo netplan apply i comprovem la xarxa amb un ip a.

![](Aspose.Words.37452ff2-1b29-43dd-92ea-6e9ae4919ac6.003.png)

Instalar el servei DHCP en Ubuntu Server (amb dues interficies)- isc-dhcp-server. Configurem el rango de IPs que donara el nostre servidor dhcp

![](Aspose.Words.37452ff2-1b29-43dd-92ea-6e9ae4919ac6.004.png)

Configurem la interficie per defecte que repartira les ips dins del rango:

![](Aspose.Words.37452ff2-1b29-43dd-92ea-6e9ae4919ac6.005.png)

Reiniciem el servidor i comprovem el seu estat. 

Sudo systemctl restart isc-dhcp-server sudo systemctl status isc-dhcp-server

![](Aspose.Words.37452ff2-1b29-43dd-92ea-6e9ae4919ac6.006.png)

Obrim el client desktop, i establim que ens done ip per dhcp.

![](Aspose.Words.37452ff2-1b29-43dd-92ea-6e9ae4919ac6.007.png)

Comprovem que ens dona una ip dins del rango establit anteriorment.

![](Aspose.Words.37452ff2-1b29-43dd-92ea-6e9ae4919ac6.008.png)Una vegada esta tot correcte, anem a fer una reserva de ip per mac al client firefox connectat al switch.

Tornem a obrir el fitxer de configuració del isc-dhcp.server.

![](Aspose.Words.37452ff2-1b29-43dd-92ea-6e9ae4919ac6.009.png)

Afegim al final del fitxer el host al que volem fer la reserva, la seua mac i la adreça que volem especificarli. Guardem el fitxer i reiniciem el servei.

Sudo systemctl restart isc-dhcp-server.

Una vegada configurat, obrim el nostre client firefox i comprovem que ens dona la ip reservada.

![](Aspose.Words.37452ff2-1b29-43dd-92ea-6e9ae4919ac6.010.png)

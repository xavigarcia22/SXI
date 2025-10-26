![](Aspose.Words.f8aa2ef5-cf57-4161-aedb-701175ce8b19.001.png)

Configurar ip a la interficie ether4 al Mikrotik:

![](Aspose.Words.f8aa2ef5-cf57-4161-aedb-701175ce8b19.002.png)

![](Aspose.Words.f8aa2ef5-cf57-4161-aedb-701175ce8b19.003.png)

Configurar servidor dhcp:

![](Aspose.Words.f8aa2ef5-cf57-4161-aedb-701175ce8b19.004.png)

![](Aspose.Words.f8aa2ef5-cf57-4161-aedb-701175ce8b19.005.png)

Una vegada configurat el servidor, hi ha que fer nat desde firewall: Especifiquem la interficio ether1 que es la que dona ixida cap el nat.

![](Aspose.Words.f8aa2ef5-cf57-4161-aedb-701175ce8b19.006.png)

![](Aspose.Words.f8aa2ef5-cf57-4161-aedb-701175ce8b19.007.png)

Si el mikrotik no detectara porta de enllaç hi ha que apuntar: Porta de enllaç: 192.168.122.1  Default: 0.0.0.0

![](Aspose.Words.f8aa2ef5-cf57-4161-aedb-701175ce8b19.008.png)

Iniciem el ubuntu server i comprovem que rep ip dins del rango especificat i te ixida a internet.

![](Aspose.Words.f8aa2ef5-cf57-4161-aedb-701175ce8b19.009.png)
Xavi Garcia Ferrando   2 ASIX

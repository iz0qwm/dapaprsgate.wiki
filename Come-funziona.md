Due software sono necessari.

**dapaprsgate.py** si occupa della trasmissione da APRS a DAPNET.  
Si collega al server aprs e rimane in ascolto.  
Inoltre, crea una lista di nominativi che vogliono essere raggiunti da dapnet su aprs. che verrà letta dall'altro software che si occupa dei messaggi da DAPNET ad APRS.  
Questa lista viene rinnovata ogni 5 minuti.

**dapaprsgate_trx.py** si occupa della trasmissione da DAPNET ad APRS.  
Usa un altro server APRS per inviare i messaggi.   
_Per funzionare ha bisogno di un software Unipager_ da cui prelevare via API REST i messaggi.  
Questo transmitter virtuale/dummy dovrà essere configurato in dapnet, in un _gruppo di transmitters denominato APRS_.  
_Il software deve risiedere sulla stessa macchina dove gira il Core_ perchè di esso, ne leggerà il file **State.json**, utilizzandolo per prelevare l'associazione RIC/nominativo da utilizzare per inviare i messaggi su APRS.  
I messaggi su APRS verranno inviati solo ai nominativi presenti nella lista creata dall'altro software.
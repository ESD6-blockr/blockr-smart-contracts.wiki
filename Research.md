Before we began developing we had to do some research into Smart Contracts. 

You will find our findings below (in Dutch)

## Hoe zorg je er voor dat niet heel de blockchain vol komt te staan met alleen SCs?
Transacties met smart contracts zijn qua verwachte grootte minder als 5 kb. Je kan bij het afronden van een smart contract deze laten self destructen, en hiermee de bytecode uit de transactie kan verwijderen. Dit houdt overigens wel in, dat als er later opnieuw currency binnenkomt op die transactie, deze onbruikbaar wordt aangezien de smart contract er niets meer mee kan. Simpel gezegd: De currency blijft dan in een afwachtende staat zonder einde. https://solidity.readthedocs.io/en/latest/introduction-to-smart-contracts.html#deactivate-and-self-destruct gaat er dieper op in.

## Requirements
Voor een smart contract engine zijn de volgende onderdelen nodig
Een programmeertaal die kan worden omgezet naar bytecode, zodat deze op de blockchain kan worden gezet.
Een virtual machine die lokaal draait in de wallet, die de bytecode kan decode en dan de smart contract uitvoert. 
Een front-end UI waarmee gebruikers smart contracts aan kunnen maken.

doemaardave



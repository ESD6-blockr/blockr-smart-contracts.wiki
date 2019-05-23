# How to execute a method?
## Gather all the information
To execute a method you need four things. First you need the contract ID, this is given in the wallet. Secondly you need the contract, this is explained in <<<>>>. The third thing you need is the method you want to call in the contract and lastly you need the parameters that fit this method. 
## Send the information
Since you now have everything needed to execute a method in the contract it’s time to serialize it in JSON format and send it from the wallet to the validator. The validator forwards this to the engine, which, on his turn executes the method. After the execution, the engine returns a to JSON serialized contract with return values to the validator. Then the return values are returned to the wallet and the transactions are made on the blockchain by the validator. Now the execution of the method is completely done.

## Flow visualization
![](https://github.com/ESD6-blockr/blockr-smart-contracts/blob/master/wiki/methode_uitvoeren.jpeg)
# `public BigInteger ToBigInteger()`
##  Popis
Metoda převede číslo reprezentované vektorem reziduí zpět které je ve formátu BigInteger ze System.Numerics

## Poznámky
Metoda je rychlejší než [[ToString|ToString]], avšak výsledek je totožný.

## Algotimus
Číslo se hledá pomocí opakovaného přidávání prvního čísla z [[_primes|_primes]] k prvnímu číslu z [[_vector|_vector]] a postupnému modulo dalšími prvky z _primes dokud se všechna neshodují s příslušnými zbytky z _vector. 
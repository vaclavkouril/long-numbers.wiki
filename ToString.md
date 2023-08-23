# `public new string ToString()`
##  Popis
Metoda převede číslo reprezentované vektorem reziduí zpět které je ve formátu string. Nevyužívá BigInteger narozdíl od [[ToBigInteger|ToBigInteger]].

## Poznámky
Metoda je pomalejší než [[ToBigInteger|ToBigInteger]], avšak výsledek je totožný.

## Algoritmus
Funguje na základě stejného algoritmu jako [[ToBigInteger|ToBigInteger]], avšak pro znovu příčítání využívaná funkce [[StringNumAddition|StringNumAddition]] a modulo pomocí [[StringModulo|StringModulo]].
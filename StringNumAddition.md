# `private string StringNumAddition(string num1, string num2)`
##  Popis
Sečte dvě libovolně dlouhá čísla cifru po cifře

## Algoritmus
Metoda obsahuje vnitřní metodu `List<int> ForLoop(char[] biggerNum, char[] smallerNum)` která převede pole char číslovek a sečte zleva do prava vyžaduje tedy v parametrech číslo reprezentováni zprava doleva (jednotky na indexu 0). Výsledek z ForLoop se nakonec převede do chtěného string formátu ve standatní reprezentaci (jednotky na nejvyšším indexu).

## Využití
* [[ToString|ToString]]
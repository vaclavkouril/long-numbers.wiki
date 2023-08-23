# `public static LongNumber operator /(LongNumber numerator, LongNumber nominator)`
##  Popis
Celočíselně vydělí `numerator` pomocí `nominator`

## Algoritmus
Jedná se o dělení po cifrách podobné [[StringModulo|StringModulo]] kde se musí čísla nejdříve převést z vektorů na `string` protože dělení po složkách vektorů je méně efektivní. Výsledek je vytvořen jako nové [[LongNumber|Programátorská dokumentace#LongNumber class]] které je následně vráceno.
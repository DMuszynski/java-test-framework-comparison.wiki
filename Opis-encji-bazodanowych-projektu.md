## Opis podrozdziału
W tym podrozdziale zajmę się omówieniem encji bazodanowych wykorzystywanych w projekcie, przy czym zostaną omówione tutaj zarówno same encje, ich pola, funkcjonalności oraz relacje z innymi encjami.

### Opis encji bazodanowych projektu

**User** -  encja definiująca użytkownika systemu.<br> Zawiera on takie pola jak:
 * id - identyfikator użytkownika,
 * email - unikalny adres email użytkownika, wykorzystywany przy rejestracji użytkownika,
 * username - unikalna nazwa użytkownika, wykorzystywana podczas logowania do systemu,
 * password - hasło użytkownika, wykorzystane podczas logowania do systemu,
 * isLocked - pole typu boolean, określające czy konto użytkownika jest zablokowane,
 * isEnabled - pole typu boolean, określające czy konto użytkownika jest aktywne,
 * authorities - zbiór autorytetów/ról użytkownika np. autorytet użytkownika, bądź administratora.
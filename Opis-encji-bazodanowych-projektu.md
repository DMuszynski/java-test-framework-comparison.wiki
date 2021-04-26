## Opis podrozdziału
W tym podrozdziale zajmę się omówieniem encji bazodanowych wykorzystywanych w projekcie, przy czym zostaną omówione tutaj zarówno same encje, ich pola, funkcjonalności oraz relacje z innymi encjami.

### Opis encji bazodanowych projektu

**User** -  encja definiująca użytkownika systemu.<br> Zawiera ona takie pola jak:
 * id - identyfikator użytkownika,
 * email - unikalny adres email użytkownika, wykorzystywany przy rejestracji użytkownika,
 * username - unikalna nazwa użytkownika, wykorzystywana podczas logowania do systemu,
 * password - hasło użytkownika, wykorzystane podczas logowania do systemu,
 * isLocked - pole typu boolean, określające czy konto użytkownika jest zablokowane,
 * isEnabled - pole typu boolean, określające czy konto użytkownika jest aktywne,
 * authorities - zbiór autorytetów/ról użytkownika np. autorytet użytkownika, bądź administratora.<br> Jest on powiązany z użytkownikiem relacją wiele do wielu.

<br>

**Authority** -  encja definiująca autorytet użytkownika systemu.<br> Zawiera ona takie pola jak:
 * id - identyfikator autorytetu,
 * authorityType - pole typu enum definiujące typ autorytetu np. ROLE_USER, ROLE_ADMIN,
 * users - zbiór użytkowników posiadających owe autorytety. Powiązanie wiele do wielu.

<br>

**Token** -  encja definiująca token użytkownika systemu potrzebny do potwierdzenia rejestracji.<br> Zawiera ona takie pola jak:
 * user_id - identyfikator użytkownika,
 * value - unikatowa wartość tokena,
 * user - pole definiujące użytkownika. Powiązanie jeden do wielu.

<br>


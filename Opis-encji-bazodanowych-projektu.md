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

**Production** -  encja definiująca abstrakcyjną produkcje dla seriali oraz filmów w systemie.<br> Zawiera ona takie pola jak:
 * id - identyfikator produkcji,
 * name - nazwa produkcji,
 * description - opis produkcji,
 * releaseDate - data premiery,
 * productionPlace - miejsce produkcji
 * genre - gatunek produkcji
 * images - zdjęcia z filmu. Relacja jeden do wielu.
 * rating - ocena filmu. Relacja jeden do wielu.
 * cast - obsada filmowa. Relacja jeden do wielu.

<br>

**Film** - encja definiująca produkcje filmową w systemie.<br> Zawiera ona takie pola jak:
 * production_id - identyfikator produkcji.
 * direction - reżyseria filmu.
 * scenario - scenariusz filmu.

**Series** - encja definiująca produkcje serialową w systemie.<br> Zawiera ona takie pola jak:
 * production_id - identyfikator produkcji.
 * creator - twórcy serialu

**Genre** - encja definiująca gatunek produkcji w systemie.<br> Zawiera ona takie pola jak:
 * id - identyfikator gatunku produkcji.
 * genreType - typ gatunku produkcji.

**ProductionGenreType** - enum zawierający typy gatunków produkcji. <br> Zawiera ona takie dane jak np.:
 * DRAMA
 * ACTION
 * COMEDY




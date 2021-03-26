## Porównanie Framework'ów Testowych
W Porównaniu struktur testowych skupie się na przybliżeniu różnic, a także podobieństw pomiędzy framework'ami JUnit oraz TestNG. Celowo pomijam porównywanie frameworka Mockito, ponieważ jest on frameworkiem wspomagającym pozostałe omawiane frameworkami.

### Porównanie funkcji oferowanych przez frameworki JUnit oraz TestNG:
Zarówno frameworki TestNG, jak i JUnit wyglądają podobnie, z wyjątkiem jednej lub dwóch funkcji. Dokonajmy porównania między nimi, aby szybko zdecydować, która technologia jest bardziej korzystna dla testów jednostkowych. Poniższa tabela przedstawia funkcje obsługiwane przez oba:
| | TestNG | JUnit |
| -- | ------ | ----- |
| Obsługa adnotacji | TAK | TAK |
| Test pakietu | TAK | TAK |
| Ignorowanie przypadków testowych | TAK | TAK |
| Testowanie wyjątków | TAK | TAK |
| Obsługa Timeout'ów | TAK | TAK |
| Testy parametryczne | TAK | TAK |
| Testowanie zależności | NIE | TAK |

### Porównanie oferowanych Adnotacji przez frameworki JUnit oraz TestNG:
| Lp. | Opis | TestNG | JUnit |
|---- |----- | ------ | ----- |
| 1 | Adnotacja testowa | @Test | @Test |
| 2 | Wykonywane przed wywołaniem pierwszej metody testowej w bieżącej klasie | @BeforeClass | @BeforeClass |
| 3 | Wykonywane po wszystkich metodach testowych w bieżącej klasie | @AfterClass | @AfterClass |
| 4 | Wykonywane przed każdą metodą testową | @BeforeMethod | @Before |
| 5 | Wykonywane po każdej metodzie testowej | @AfterMethod | @After |
| 6 | Adnotacja, aby zignorować test | @Test(enable=false) | @ignore |
| 7 | Adnotacja dotycząca wyjątku | @Test(expectedExceptions = ArithmeticException.class) | @Test(expected = ArithmeticException.class) |
| 8 | Timeout | @Test(timeout = 1000) | @Test(timeout = 1000) |
| 9 | Wykonuje się przed wszystkimi testami w pakiecie | @BeforeSuite | n/a - nie dostępne, nie kompatybilne |
| 10 | Wykonuje się po wszystkich testach w pakiecie | @AfterSuite | n/a |
| 11 | Wykonywane przed uruchomieniem testu | @BeforeTest | n/a |
| 12 | Wykonywane po uruchomieniu testu | @AfterTest | n/a |
| 13 | Wykonywane przed wywołaniem pierwszej metody testowej należącej do którejkolwiek z tych grup | @BeforeGroups | n/a |
| 14 | Uruchomić po ostatniej metodzie testowej należącej do którejkolwiek z wymienionych tutaj grup | @AfterGroups | n/a |


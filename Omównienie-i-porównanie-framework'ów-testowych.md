## Testowania Oprogramowania

Cykl życia rozwoju oprogramowania obejmuje różne fazy rozwoju oprogramowania, które obejmują analizę wymagań, definiowanie wymagań, projektowanie, kodowanie, testowanie i wdrażanie. Testowanie oprogramowania odgrywa kluczową rolę w procesie tworzenia oprogramowania, ponieważ umożliwia jego wydajne wdrażanie. Ma ono na celu również weryfikację oraz walidację oprogramowania. 

Weryfikacja oprogramowania pozwala skontrolować, czy wytwarzane oprogramowanie jest zgodne ze specyfikacją. Walidacja zaś sprawdza, czy oprogramowanie jest zgodne z oczekiwaniami użytkownika. Testowanie oprogramowania może być wdrożone w dowolnym momencie wytwarzania oprogramowania (w zależności od stosowanej metody).W zakresie tego projektu omówione zostaną cztery platformy testowe o nazwach JUnit, TestNG, Mockito oraz AssertJ.

### JUnit
JUnit jest to open source'owy szkielet służący do pisania powtarzalnych testów jednostkowych, czyli testów weryfikujących pojedyncze elementy oprogramowania, w wypadku Javy – klas, bądź metod. Weryfikacja ta w większości przypadków polega na porównywaniu wyniku testu z jakimś oczekiwanym wynikiem.

**Cechy frameworka testowego JUnit:**

* Obsługuje adnotacje
* Jest obecnie obsługiwany w wielu językach.
* Umożliwia wiele sposobów uruchamiania testów,
* Pozwala na oddzielanie testów od kodu produkcyjnego,
* Pozwala na tworzenie przypadków i scenariuszy testowych,
* Nie obsługuje jednoczesnego uruchamiania testów równoległych.
* Umożliwia tworzenie raportów dzięki wygenerowanym plikom XML.

**Poniżej przedstawiono podstawowe adnotacje w JUnit:**
| Adnotacja | Opis |
|---------- |----- |
| **@Test** | Oznacza, że ​​metoda jest metodą testową. W przeciwieństwie do adnotacji @Test JUnit 4, adnotacja ta nie deklaruje żadnych atrybutów, ponieważ rozszerzenia testów w JUnit Jupiter działają w oparciu o własne dedykowane adnotacje. Takie metody są dziedziczone, chyba że zostaną nadpisane.|
| **@BeforeEach** | Oznacza, że ​​metodę z adnotacjami należy wykonać przed każdą metodą z adnotacją @Test, @RepeatedTest, @ParameterizedTest lub @TestFactory w bieżącej klasie; analogicznie do @Before JUnit 4. Takie metody są dziedziczone, chyba że zostaną nadpisane. |
| **@AfterEach** | Oznacza, że ​​metoda z adnotacjami powinna być wykonywana po każdej metodzie z adnotacją @RepeatedTest @Test, @RepeatedTest, @ParameterizedTest lub @TestFactory w bieżącej klasie; analogicznie do JUnit 4 @After. Takie metody są dziedziczone, chyba że zostaną nadpisane. |
| **@BeforeAll** | Oznacza, że ​​metoda z adnotacjami powinna zostać wykonana przed wszystkimi: @RepeatedTest @Test , @RepeatedTest, @ParameterizedTest i @TestFactory w bieżącej klasie; analogicznie do @BeforeClass JUnit 4. Takie metody są dziedziczone (chyba że są ukryte lub przesłonięte ) i muszą być static (chyba że używany jest cykl życia instancji testowej "na klasę"). |
| **@AfterAll** | Oznacza, że ​​metoda z adnotacjami powinna zostać wykonana po wszystkich @RepeatedTest @Test , @RepeatedTest, @ParameterizedTest i @TestFactory w bieżącej klasie; analogiczny do JUnit 4 @AfterClass . Takie metody są dziedziczone (chyba że są ukryte lub przesłonięte) i muszą być static (chyba że używany jest cykl życia instancji testowej "na klasę"). |



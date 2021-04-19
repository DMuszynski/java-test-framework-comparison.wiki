## Porównanie Framework'ów Testowych Junit oraz TestNG
W porównaniu struktur testowych skupie się na przybliżeniu różnic, a także podobieństw pomiędzy framework'ami JUnit oraz TestNG. Celowo pomijam tutaj porównywanie frameworka Mockito oraz EasyMock, ponieważ są one frameworkami wspomagającym pozostałe omawiane frameworki, jednak zostaną one omówione w następnej części tego etapu.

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

### Test pakietu
Zestawy są używane do jednoczesnego wykonywania wielu testów. Pakiety można tworzyć przy użyciu zarówno TestNG, jak i JUnit. Jednak pakiety są bardziej wydajne w TestNG, ponieważ używa bardzo różnych metod wykonywania testów.
 
**Przykład użycia dla JUnit**

```java	
package pl.dmuszynski.junit	
import org.junit.runner.RunWith;		
import org.junit.runners.Suite;		

@RunWith (Suite.class)				 
@ Suite.SuiteClasses ({				 
    SuiteTest1.class,			 
    SuiteTest2.class,			 

})		 

public class JunitTest {		 
// Ta klasa pozostaje pusta, jest używana tylko jako uchwyt na powyższe adnotacje		 
}
```

**Przykład użycia dla TestNG**

TestNG używa XML do pakowania wszystkich testów w jednym miejscu. Poniżej xml opisuje użycie pakietu podczas pracy z TestNG:

```xml	
<!DOCTYPE suite SYSTEM "http://beust.com/testng/testng-1.0.dtd" >
<suite name="My test suite">
<test name="testing">
<classes>
<class name="pl.dmuszynski.SuiteTest1" />
<class name="pl.dmuszynski.SuiteTest2" />
</classes>
</test>
</suite>
```

### Ignorowanie przypadków testowych
Używając obu, możemy pominąć test.
 
**Przykład użycia dla JUnit**
```java	
@Ignore
public void method1() 
{
    System.out.println("Using @Ignore , this execution is ignored");
}
```

**Przykład użycia dla TestNG**
```java	
@Test(enabled=false)
public void TestWithException()
{  
    System.out.println("Method should be ignored as it's not ready yet");
}
```

### Testowanie wyjątków
Testowanie wyjątków jest dostępne zarówno w TestNG, jak i JUnit. Służy do sprawdzenia, który wyjątek jest wyrzucany z testu.

**Przykład użycia dla JUnit**
```java	
@Test(expected = ArithmeticException.class)  
public void divideByZero() 
{  
    int i = 1/0;
}
```

**Przykład użycia dla TestNG**
```java	
@Test(expectedExceptions = ArithmeticException.class)  
public void divideByZero()
{  
    int i = 1/0;
}
```

### Timeout
Ta funkcja jest zaimplementowana zarówno w TestNg, jak i JUnit. Timeout służy do przerwania testu, który trwa dłużej niż określony czas (w milisekundach).

**Przykład użycia dla JUnit**
```java	
@Test(timeout = 1000)  
public void method1()
{  
    while (true);  
}
```

**Przykład użycia dla TestNG**
```java	
@Test(timeOut = 1000)  
public void method1()
{  
    while (true);  
}
```

### Testy sparametryzowane
JUnit zapewnia łatwiejsze i bardziej czytelne podejście do testowania, znane jako testy sparametryzowany. Zarówno TestNG, jak i JUnit obsługują sparametryzowane testy, ale różnią się sposobem definiowania wartości parametru.

**Przykład użycia dla JUnit**
```java	
@RunWith(value = Parameterized.class)
public class JunitTest{
    
    private int number;
    
    public JunitTest6(int number)
    {
        this.number = number;
    }

    @Parameters
    public static Collection<Object[]> data() 
    {
        Object[][] data = new Object[][] { { 1 }, { 2 }, { 3 }, { 4 } };
        returnArrays.asList(data);
    }
     
    @Test
    public void parameterTest()
    {
        System.out.println("Parameterized Number is : " + number);
    }
}
```

**Przykład użycia dla TestNG**

W TestNG, plik XML lub „@DataProvider” jest używany jako parametr do testowania.

Tutaj adnotacja @Parameters zadeklarowana w metodzie wymaga parametru do testowania. Dane użyte jako parametr zostaną dostarczone w plikach konfiguracyjnych XML TestNG. W ten sposób możemy ponownie wykorzystać pojedynczy przypadek testowy z różnymi zestawami danych i uzyskać różne wyniki.
```java	
public class Test1 {
    @Test
    @Parameters(value="number")
    public void parameterTest(int number)
    {
        System.out.println("Parameterized Number is : " + number);
    }    
}
```
Plik xml do użycia dla powyższej klasy:
```xml	
<!DOCTYPE suite SYSTEM "http://beust.com/testng/testng-1.0.dtd" >
<suite name="My test suite">
<test name="testing">
    
<parameter name="number" value="2"/>    

<classes>
<class name="pl.dmuszynski.Test1" />
</classes>
</test>
</suite>
```
# Spring Boot - Testing

## 1. Software Testing
### i. Types of Testing
> There are two types of testing technique
> - Manual Testing: Manual testing includes testing software manually without using any automated tool or script. In this type, the tester takes over the role of an end-user and tests the software to identify any unexpected behavior or bug. It can be unit testing, integration testing, system testing, and user acceptance testing.
> - Automation Testing: Automation testing, which is also known as Test Automation, is when the tester writes scripts and uses other software to test the product. This process involves the automation of a manual process. Apart from regression testing, automation testing is also used to test the application from load, performance, and stress points of view. It increases test coverage, improves accuracy, and saves time and money in comparison to manual testing.
### ii. Methods of Testing
> There are many methods that can be used for software testing, but we mainly describe
> - Black-box Testing:  The technique of testing without having any knowledge of the interior workings of the application is called black-box testing. The tester is oblivious to the system architecture and does not have access to the source code. Typically, while performing a black-box test, a tester will interact with the system's user interface by providing inputs and examining outputs without knowing how and where the inputs are worked upon.
### iii. Levels of Testing

## 2. JUnit
### i. JUnit lifecycle
- JUnit 4 LifeCycle

![junit4 lifecycle](https://www.softwaretestinghelp.com/wp-content/qa/uploads/2019/12/sequential-workflow-of-the-lifecycle-annotations-for-JUnit-4.1.png)
1. The method annotated with @BeforeClass is executed once at the start of the class.
2. The method annotated with @Before executes before Testcase 1 begins.
3. The method Testcase1 annotated with @Test is the testcase in the class.
4. The method annotated with @After runs after Testcase 1 completes execution.
5. The method annotated with @Before executes before Testcase 2 begins.
6. The method Testcase2 annotated with @Test is the testcase in the class.
7. The method annotated with @After runs after Testcase 2 completes execution.
8. The method annotated with @AfterClass is executed once at the end of the class after both testcase 1 and 2 are executed.

- JUnit 5 LifeCycle

![junit5 lifecycle](https://www.softwaretestinghelp.com/wp-content/qa/uploads/2019/12/sequential-workflow-of-the-lifecycle-annotations-for-JUnit-5.1.png)
1. The method annotated with @BeforeAll is executed once at the start of the class.
2. The method annotated with @BeforeEach executes before Testcase 1 begins.
3. The method Testcase1 annotated with @Test is the testcase in the class.
4. The method annotated with @AfterEach runs after Testcase 1 completes execution.
5. The method annotated with @BeforeEach executes before Testcase 2 begins.
6. The method Testcase2 annotated with @Test is the testcase in the class.
7. The method annotated with @AfterEach runs after Testcase 2 completes execution.
8. The method annotated with @AfterAll is executed once at the end of the class after both testcase 1 and 2 are executed.

### ii. Dependency
```xml
<dependency>
  <groupId>junit</groupId>
  <artifactId>junit</artifactId>
  <version>4.13.2</version>
</dependency>
```
### iii. Common JUnit Annotations
- @Test
> Denotes a method as a test method.
- @BeforeClass (JUnit 4) vs @BeforeAll (JUnit 5)
> - The annotated method executes before all the test methods in a test class are executed.
> - This annotation can be used when you wish to set up resources or test data at the class level.
> - As this method is annotated with @BeforeClass/@BeforeAll is executed only once for a test class and the copy of the method gets shared across the class, and the method must be stated static.
- @Before (JUnit 4) @BeforeEach (JUnit 5)
> - The annotated method executes before the execution of each test method in the test class.
> - This annotation can be used when you wish to have the resources or test data set up just before the initiation of each test.
- @After (JUnit 4) @AfterEach (JUnit 5)
> - The annotated method executes after each test method in the test class executes.
> - This annotation can be used when you wish to have to release used resources or test data after each test case runs.
- @AfterClass (JUnit 4) @AfterAll (JUnit 5)
> - The annotated method executes after all the test methods in a test class execute.
> - This annotation can be used when you wish to release the used resources or test data at the class level.
> - As this method is annotated with @AfterClass/@AfterAll and is executed only once for a test class and the copy of the method gets shared across the class, the method must be stated static.
- @Ignore
> Temporarily disable the execution of a specific test.
- @Test (expected = Exception.class)
> Test the given exception, if not the test will fail.
- @Test(timeout=500)
> Test taking longer than 500 milliseconds, if not the test will fail.
### iv. Common Assertions
| No  | Testing Annotation  | Description                                                           |
|-----|---------------------|-----------------------------------------------------------------------|
| 1.  | assertEquals        | Assert that the expected and the actual values are equal              |
| 2.  | assertArrayEquals   | Assert that two arrays are equals                                     |
| 3.  | assertNotNull       |  Test if an object is not null                                        |
| 4.  | assertNull          |  Test if an object is null                                            |
| 5.  | assertTrue          | Assert that condition is true                                         |
| 6.  | assertFalse         | Assert that condition is false                                        |
| 7.  | assertSame          | Assert that items refer to the same object                                |
| 8.  | assertNotSame       | Assert that items do not refer to the same object                         |
| 9.  | assertThrows        | A way to assert if an executable throws the specified exception type  |
| 10. | fail                | Fails a test with the given message.                                  |
### v. Parameterized Test
- Dependency
```xml
<dependency>
    <groupId>pl.pragmatists</groupId>
    <artifactId>JUnitParams</artifactId>
    <version>1.0.5</version>
    <scope>test</scope>
</dependency>
```
- Using parameterized test for the following example
```java
public class Calculator {
    public int sum(int first, int second) {
        return first + second;
    }
}
```
Solution 1: Using Collection Objects
```java
@RunWith(Parameterized.class)
@Category(Calculator.class)
public class CalculatorTest {
    private Calculator calculator;
    private int first;
    private int second;
    private int expectedSum;

    @Before
    public void setup() {
        calculator = new Calculator();
    }
	
	public CalculatorTest(int first, int second, int total) {
        this.first = first;
        this.second = second;
        this.expectedSum = total;
    }
    
    //Add a list of testing objects
    @Parameterized.Parameters(name = "Sum of {0} + {1} = {2}")
    public static Collection<Object[]> data() {
        return Arrays.asList(new Object[][] {
              { 0, 0, 0 }, { 1, 1, 2 }
        });
    }
    
    //Add method testing
    @Test
    public void shouldReturnCorrectSum() {
       int actualSum = calculator.sum(first, second);
       Assert.assertEquals(expectedSum, actualSum);
    }
}
```
Solution 2: Assign data directly to Parameters
```java
@RunWith(JUnitParamsRunner.class)
@Category(Calculator.class)
public class CalculatorTest {
    @Test
    @Parameters({"0, 0, 0","1, 1, 2"})
    public void shouldReturnCorrectSum_V1(int first, int second, int total) {
       Calculator calculator = new Calculator();
       int actualSum = calculator.sum(first, second);
       Assert.assertEquals(total, actualSum);
    }
}
```
Solution 3: Using Collection Objects and pointing the parameter order
```java
@RunWith(Parameterized.class)
@Category(Calculator.class)
public class CalculatorTest {
    @Parameterized.Parameters
    public static Collection<Object[]> data() {
        return Arrays.asList(new Object[][]{
			{0, 0, 0},
			{1, 1, 2}
        });
    }
    @Parameterized.Parameter(value = 0)
    public int first;
    @Parameterized.Parameter(value = 1)
    public int second;
    @Parameterized.Parameter(value = 2)
    public int result;

    @Test
    public void shouldReturnCorrectSum() {
        Calculator calculator = new Calculator();
        int actualSum = calculator.sum(first, second);
        Assert.assertEquals(expectedSum, actualSum);
    }
}
```
Solution 4: Using Collection Objects and pointing the method
```java
@RunWith(Parameterized.class)
@Category(Calculator.class)
public class CalculatorTest {
    private Collection<Object[]> parametersToTestAdd() {
        return Arrays.asList(new Object[][] {
              { 0, 0, 0 }, { 1, 1, 2 }
        });
    }

    @Test
    @Parameters(method = "parametersToTestAdd")
    public void shouldReturnCorrectSum_V2(int first, int second, int total) {
        Calculator calculator = new Calculator();
        int actualSum = calculator.sum(first, second);
        Assert.assertEquals(total, actualSum);
    }
}
```
Solution 5: Using Collection Objects and TestDataProvider.java
```java
//TestDataProvider.java
public class TestDataProvider {
    public static Object[] provideBasicData() {
        return new Object[]{
              new Object[]{1, 2, 3}, 
              new Object[]{-10, 30, 20}, 
              new Object[]{15, -5, 10}, 
              new Object[]{-5, -10, -15}};
    }
}
```
```java
@RunWith(Parameterized.class)
@Category(Calculator.class)
public class CalculatorTest {
    @Test
    @Parameters(source = TestDataProvider.class)
    public void shouldReturnCorrectSum_V3(int first, int second, int total) {
        Calculator calculator = new Calculator();
        int actualSum = calculator.sum(first, second);
        Assert.assertEquals(total, actualSum);
    }
}
```
Solution 6: Using Collection Objects and csv file
```csv
//Save JunitParamsTestParameters.csv to the resources directory
1,2,3
-10, 30, 20
15, -5, 10
-5, -10, -15
```
```java
@RunWith(Parameterized.class)
@Category(Calculator.class)
public class CalculatorTest {
    @Test
    @FileParameters("src/test/resources/JunitParamsTestParameters.csv")
    public void shouldReturnCorrectSum_V4(int first, int second, int expectedValue) {
        Calculator calculator = new Calculator();
        int actualSum = calculator.sum(first, second);
        Assert.assertEquals(expectedValue, actualSum);
    }
}
```
### vi. Test non-public fields, non-public methods, and inject dependency
- Test non-public fields
```java
public class Employee {
    //Test the id field
    private Integer id;
    private String name;    
}
```
```java
public class EmployeeTest {
    @Test
    public void whenNonPublicField_thenReflectionTestUtilsSetField() {
        Employee employee = new Employee();
        ReflectionTestUtils.setField(employee, "id", 1);
        assertTrue(employee.getId().equals(1));
    }
}
```
- Test non-public methods
```java
public class Employee {
    private Integer id;
    private String name; 
    
    //setters/getters

    //Test the employeeToString method
    private String employeeToString(){
        return "id: " + getId() + "; name: " + getName();
    }
}
```
```java
public class EmployeeTest {
    @Test
    public void whenNonPublicMethod_thenReflectionTestUtilsInvokeMethod() {
        Employee employee = new Employee();
        ReflectionTestUtils.setField(employee, "id", 1);
        employee.setName("Smith, John");
        assertTrue(ReflectionTestUtils.invokeMethod(employee, "employeeToString").equals("id: 1; name: Smith, John"));
    }
}
```
- Test inject dependency
```java
@Component
public class HRService {
    public String getEmployeeStatus(Integer employeeId) {
        return "Inactive";
    }
}

@Component
public class EmployeeService {
    //Inject HRService 
    @Autowired
    private HRService hrService;

    public String findEmployeeStatus(Integer employeeId) {
        return "Employee " + employeeId + " status: " + hrService.getEmployeeStatus(employeeId);
    }
}
```
```java
public class EmployeeServiceTest {
    @Test
    public void whenInjectingMockOfDependency_thenReflectionTestUtilsSetField() {
        Employee employee = new Employee();
        ReflectionTestUtils.setField(employee, "id", 1);
        employee.setName("Smith, John");

        HRService hrService = mock(HRService.class);
        when(hrService.getEmployeeStatus(employee.getId())).thenReturn("Active");
        EmployeeService employeeService = new EmployeeService();

        // Inject mock into the private field
        ReflectionTestUtils.setField(employeeService, "hrService", hrService);
        assertEquals("Employee " + employee.getId() + " status: Active", employeeService.findEmployeeStatus(employee.getId()));
    }
}
```
# Table of contents
1. [Software Testing](#1-software-testing)
    1. [Types of Testing](#i-types-of-testing)
    2. [Methods of Testing](#ii-methods-of-testing)
    3. [Levels of Testing](#iii-levels-of-testing)
2. [JUnit](#2-junit)
    1. [JUnit lifecycle](#i-junit-lifecycle)
    2. [Dependency](#ii-dependency)
    3. [Common JUnit Annotations](#iii-common-junit-annotation)
    4. [Common Assertions](#iv-common-assertion)
    5. [Parameterized Test](#v-parameterized-test)
    6. [Test non-public fields, non-public methods, and inject dependency](#vi-reflectiontestutil)
3. [Mockito](#3-mockito)
    1. [Dependency](#i-dependency)
    2. [Enable Mockito](#ii-enable-mockito)
    3. [Mockito test structure](#iii-mockito-test-structure)
    4. [Common Mockito Annotations](#iv-common-mockito-annotation)
    5. [Common Argument Matchers](#v-common-argument-matcher)
    6. [Mockito.mock() vs @Mock](#vi-mockito.mock-vs-mock-annotation)
    7. [Mockito.spy() vs @Spy](#vii-mock-annotation-vs-spy-annotation)
    8. [Mockito.mock() vs Mockito.spy()](#viii-mockito.mock-vs-mockito.spy)
    9. [@Mock vs @Spy](#ix-mockito-annotation-vs-spy-annotation)
    10. [@Mock vs @InjectMocks](#x-mockito-annotation-vs-mockito-injectmocks)
    11. [@MockBean](#xi-mockbean-annotation)
    12. [@Captor](#xii-captor-annotation)
4. [MockMvc](#4-TestNG)
5. [MockWebServer](#5-MockWebServer)
6. [TestNG](#6-TestNG)
7. [PowerMock](#7-PowerMock)
8. [WireMock](#8-PowerMock)
9. [PostMan](#9-PostMan)
10. [Selenium](#10-Selenium)
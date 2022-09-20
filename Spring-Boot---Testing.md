# Spring Boot - Testing

## 1. Software Testing
### i. Types of Testing
> There are two types of testing technique
> - Manual Testing: Manual testing includes testing software manually without using any automated tool or script. In this type, the tester takes over the role of an end-user and tests the software to identify any unexpected behavior or bug. It can be unit testing, integration testing, system testing, and user acceptance testing.
> - Automation Testing: Automation testing, which is also known as Test Automation, is when the tester writes scripts and uses other software to test the product. This process involves the automation of a manual process. Apart from regression testing, automation testing is also used to test the application from load, performance, and stress points of view. It increases test coverage, improves accuracy, and saves time and money in comparison to manual testing.
### ii. Methods of Testing
> There are many different methods that can be used for software testing, but we mainly describe
> - Black-box Testing:  The technique of testing without having any knowledge of the interior workings of the application is called black-box testing. The tester is oblivious to the system architecture and does not have access to the source code. Typically, while performing a black-box test, a tester will interact with the system's user interface by providing inputs and examining outputs without knowing how and where the inputs are worked upon.
### iii. Levels of Testing

## 2. JUnit
### i. JUnit lifecycle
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
### vi. Test non-public fields, non-public methods, and inject dependency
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

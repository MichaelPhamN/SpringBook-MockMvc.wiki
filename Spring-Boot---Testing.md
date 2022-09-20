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
### iv. Common Assertions
### v. Parameterized Test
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

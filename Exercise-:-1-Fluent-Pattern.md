# Let's start with our first exercise to implement the  fluent pattern in a framework

## Step 1: Create a copy of a page class (if you want to use the existing class go ahead but it is better for understanding to copy)

create a copy of file `src/main/java/pages/RegistrationPage.java` in the same directory and rename it as `RegistrationFluentPage.java`


***


## Step 2: Update the methods to return this

For the methods that we want to include in a fluent pattern, we just need to return this and change the method signature like 

``` 
  public RegistrationFluentPage navigateByUrl(){
        this.driver.get(this.url+navigationUrl);
        return this;
    }

 public RegistrationFluentPage enterFirstName(String name){
        waitAndSendKeys(firstNameCss,name);
        return this;
    }

    public RegistrationFluentPage enterLastName(String name){
        waitAndSendKeys(lastNameCss,name);
        return this;
    }
```

***

## Step 3: Lastly just use it in a test case and use the fluent way of writing test cases

Go to `src/test/java/tests/RegistrationTests.java` and write a test case 

```
@Test
    public void testDobErrorFluent(){
        RegistrationFluentPage registrationFluentPage = new RegistrationFluentPage(DriverManager.getDriver());
        registrationFluentPage.navigateByUrl().enterFirstName("Itachi").enterLastName("Uchiha").submitForm();
        Assert.assertTrue(registrationFluentPage.isDobErrorDisplayed(),"Dob error is not displayed");
    }
```
# Implementing different types of singleton

## Defining the problem

### Step 1 Create a dummy DB Utility 

Create a file at `src/main/java/utilities/DbUtil.java`

```
package utilities;

public class DbUtil {

    public DbUtil(){
        System.out.println("DbUtil Constructor called, Database connection opened"+ this.hashCode());
        //initialize connection
    }

    public void runQuery(String query){
        System.out.println("Query : "+ query + " ran");
    }

    public void printConfit(){
        System.out.println("DbUtil Configuration");
    }

}
```

### Step 2 Utilise this utility

Create a test file at `src/test/java/tests/DbUtilTests.java`

```
package tests;

import Base.BaseTest;
import org.testng.annotations.Test;
import utilities.DbUtil;
import utilities.DbUtilSingleton;

public class DbUtilTests extends BaseTest {

    @Test
    public void dbUtilTest1(){
        DbUtil dbUtil = new DbUtil();
        dbUtil.runQuery("dbUtilTest1 select * from table");
    }

    @Test
    public void dbUtilTest2(){
        DbUtil dbUtil = new DbUtil();
        dbUtil.runQuery("dbUtilTest2 select * from table");
    }

    @Test
    public void dbUtilTest3(){
        DbUtil dbUtil = new DbUtil();
        dbUtil.runQuery("dbUtilTest3 select * from table");
    }

}
```

run the above file and notice that DBUtil constructor will launch as many times as its instance is created

### Step 3 Now create a singleton class

```
package utilities;

public class DbUtilSingleton {

    private DbUtilSingleton(){
        System.out.println("DbUtilSingleton Constructor called, Database connection opened"+ this.hashCode());
        //initialize connection
    }

    // Early Initialization
    final static DbUtilSingleton dbUtilSingleton = new DbUtilSingleton();

    static public DbUtilSingleton getInstance(){
        return  dbUtilSingleton;
    }

    public void runQuery(String query){
        System.out.println("Query : "+ query + " ran");
    }

    public void printConfit(){
        System.out.println("DbUtil Configuration");
    }

}
```

### Step 4 Now create a singleton class

Add below two tests in file 

```
  @Test
    public void dbUtilTest1Singleton(){
        DbUtilSingleton dbUtilSingleton = DbUtilSingleton.getInstance();
        dbUtilSingleton.runQuery("dbUtilTest1Singleton select * from table");
    }

    @Test
    public void dbUtilTest2Singleton(){
        DbUtilSingleton dbUtilSingleton = DbUtilSingleton.getInstance();
        dbUtilSingleton.runQuery("dbUtilTest2Singleton select * from table");
    }
```

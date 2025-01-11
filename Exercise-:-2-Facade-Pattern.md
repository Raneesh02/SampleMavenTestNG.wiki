# Implementation of the Facade Pattern for Selenium Tests

## Step 1: Create a Facade Class to Interact with Multiple Components

The facade pattern simplifies complex operations by providing a unified interface. In this case, we'll create a `AddToCartFacade` class that traverses through several components to add a product to the cart seamlessly.

### File Path: `src/main/java/facades/AddToCartFacade.java`

```java
public class AddToCartFacade extends BasePage {
    public AddToCartFacade(WebDriver driver) {
        super(driver);
    }

    public CartPage addToCart(String category, int qty) {
        Homepage homepage = new Homepage(DriverManager.getDriver());
        FilterSideBar filterBar = homepage.getFilterBar();
        filterBar.selectFilterCategory(category);
        ProductDetailPage productDetailPage = homepage.selectProduct(1);
        productDetailPage.increaseProductQty(qty);
        productDetailPage.addToCart();
        return productDetailPage.goToCart();
    }
}
```

## Step 2: Create a Test Class to Validate the Facade

The test class leverages the `AddToCartFacade` to streamline the test implementation. This reduces code duplication and improves test readability.

### File Path: `src/test/java/tests/CartTests.java`

```java
public class CartTests extends BaseTest {

    @Test
    public void validateCartPageFacade() {
        AddToCartFacade addToCartFacade = new AddToCartFacade(DriverManager.getDriver());
        CartPage cartPage = addToCartFacade.addToCart("Hammer", 3);
        Assert.assertTrue(cartPage.isProceedPresent());
        Assert.assertEquals(cartPage.getProductQty(), 3);
    }
}

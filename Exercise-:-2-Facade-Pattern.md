## Let's Start with the implementation of the facade pattern

### Step 1: Create a facade class that can do traverse through two-three classes to get to our expected state

Add a file `src/main/java/facades/AddToCartFacade.java`

```
public class AddToCartFacade extends BasePage {
    public AddToCartFacade(WebDriver driver) {
        super(driver);
    }

    public CartPage addToCart(String category, int qty){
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

### Step 2

Create a test class for Cart Tests at `src/test/java/tests/CartTests.java`

```
public class CartTests extends BaseTest {

    @Test
    public void validateCartPageFacade(){
        AddToCartFacade addToCartFacade = new AddToCartFacade(DriverManager.getDriver());
        CartPage cartPage = addToCartFacade.addToCart("Hammer",3);
        Assert.assertTrue(cartPage.isProceedPresent());
        Assert.assertEquals(cartPage.getProductQty(), 3);
    }

}

```

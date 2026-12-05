# Sauce Demo Testing Types Assignment

**Name:** Dibya\
**Website:** https://www.saucedemo.com\
**Test account:** `standard_user` / `secret_sauce`

------------------------------------------------------------------------

## 1. Manual observations

### 1.1 Functional observation --- Cart

**Observation:** After adding a product to the cart, the cart page shows
the product and provides a **Remove** option. There is no `+` or `−`
control to increase or decrease the product quantity.

**Requirement expressed:** Users should be able to add products to the
cart, view the added products and their details, and remove products
from the cart.

**Review:** The absence of quantity controls is not necessarily a
defect. Sauce Demo's cart uses a simple add/remove model, and the
observed behaviour is consistent with that design.

### 1.2 Non-functional observation --- Performance

**Initial idea:** Load testing.

**Refined non-functional aspect:** The login page should load within an
acceptable time under normal network conditions.

**Review:** Load testing is a valid non-functional testing activity, but
it normally requires a load-testing tool and multiple virtual users. For
a browser-based manual observation, page-load performance is a more
directly observable aspect. No formal performance measurement or
benchmark was established during this assignment.

------------------------------------------------------------------------

## 2. Claude-generated login test cases

The following section records the test-case content generated with
Claude, organized by the original test-case identifiers. The review
comments are kept separate from the generated cases.

### 2.1 Functional test cases

#### TC-F-001 --- Valid login with standard user

-   **Precondition:** The browser is open, internet access is available,
    and the Sauce Demo login page has loaded.
-   **Test data:**
    -   Username: `standard_user`
    -   Password: `secret_sauce`
-   **Steps:**
    1.  Enter `standard_user` in the Username field.
    2.  Enter `secret_sauce` in the Password field.
    3.  Click **Login**.
-   **Expected result:**
    -   The user is redirected to `/inventory.html`.
    -   The Products page and product list are displayed.
    -   No login error is displayed.

#### TC-F-002 --- Invalid login with wrong credentials

-   **Precondition:** The Sauce Demo login page is open.
-   **Test data:**
    -   Username: `standard_user`
    -   Password: `wrong_password`
-   **Steps:**
    1.  Enter `standard_user` in the Username field.
    2.  Enter `wrong_password` in the Password field.
    3.  Click **Login**.
-   **Expected result:**
    -   The user remains on the login page.
    -   The error message is displayed:
        `Epic sadface: Username and password do not match any user in this service`.
    -   The relevant fields are highlighted to indicate the error.

#### TC-F-003 --- Empty-field validation

-   **Precondition:** The Sauce Demo login page is open.
-   **Steps and expected results:**
    1.  Leave both Username and Password fields empty, then click
        **Login**.
        -   Expected: The error message
            `Epic sadface: Username is required` is displayed and the
            user remains on the login page.
    2.  Refresh the page, enter a username but leave the Password field
        empty, then click **Login**.
        -   Expected: The error message
            `Epic sadface: Password is required` is displayed and the
            user remains on the login page.

### 2.2 Non-functional test cases

#### TC-NF-001 --- Login performance comparison

-   **Objective:** Compare login performance for a normal user and the
    deliberately slow `performance_glitch_user`.
-   **Test data:**
    -   Normal account: `standard_user` / `secret_sauce`
    -   Performance-glitch account: `performance_glitch_user` /
        `secret_sauce`
-   **Steps:**
    1.  Open Chrome DevTools and select the **Network** tab.
    2.  Enable **Preserve log**.
    3.  Log in with `standard_user` and observe the time taken for the
        login/navigation.
    4.  Repeat the login measurement three times.
    5.  Log in with `performance_glitch_user` and repeat the same
        observation three times.
    6.  Compare the observed times.
-   **Expected result:**
    -   `standard_user` should log in without an unusual delay.
    -   `performance_glitch_user` should be noticeably slower because it
        is a deliberately slow test account.
-   **Tools:** Chrome DevTools Network tab; a stopwatch may be used as a
    secondary method; Lighthouse is optional.
-   **Benchmark note:** The generated case suggested approximately three
    seconds or less for `standard_user`. This is an assumed threshold,
    not a published Sauce Demo performance requirement.

#### TC-NF-002 --- Login usability and keyboard behaviour

-   **Objective:** Check the login page's usability and keyboard
    interaction.
-   **Steps:**
    1.  Open the login page and inspect the Username and Password
        fields.
    2.  Use the Tab key to move through the controls.
    3.  Enter a password and check whether the characters are masked.
    4.  Enter valid credentials and press Enter instead of clicking
        Login.
    5.  Trigger a login error and click the error message's **X**
        control.
    6.  Inspect the page at a mobile-sized viewport, approximately 375
        px wide.
-   **Expected result:**
    -   The fields have clear labels or placeholders.
    -   Keyboard focus follows a logical order and is visible.
    -   Password characters are masked.
    -   Pressing Enter submits the login form.
    -   The X control dismisses the error message.
    -   The page remains usable at the mobile viewport without unwanted
        horizontal scrolling.

### 2.3 Review of Claude's login test cases

  -----------------------------------------------------------------------
  Test case                           Review
  ----------------------------------- -----------------------------------
  TC-F-001                            Accepted. It checks the main
                                      successful login path and verifies
                                      the destination page.

  TC-F-002                            Accepted. The expected result
                                      should also make clear that the
                                      user must not gain access to the
                                      inventory page.

  TC-F-003                            Valid, but it combines two
                                      validation scenarios: both fields
                                      empty and password empty. Ideally,
                                      these would be separate test cases.
                                      They are retained together here to
                                      preserve the generated set of three
                                      functional cases.

  TC-NF-001                           The performance comparison is
                                      useful, especially because
                                      `performance_glitch_user` is
                                      intentionally slow. However, the
                                      suggested three-second threshold is
                                      an assumption, not an official
                                      requirement. Actual measurements
                                      should be recorded before judging
                                      pass/fail.

  TC-NF-002                           Accepted. It covers usability and
                                      keyboard behaviour. Password
                                      masking is also relevant to
                                      security.
  -----------------------------------------------------------------------

**Comparison with my manual understanding:** My own functional
observation focused on cart behaviour, while Claude generated login
scenarios. The generated cases broadened the test coverage. However,
AI-generated expected results and performance thresholds still need to
be checked rather than accepted automatically.

------------------------------------------------------------------------

## 3. Testing approach for one functional test case

**Selected test case:** TC-F-001 --- Valid login with standard user.

The selected test case is an example of **Black Box Testing**. This is
because the test can be performed without accessing or understanding the
application's internal source code. We provide valid login credentials
and verify whether the application redirects the user to the inventory
page.

------------------------------------------------------------------------

## 4. Claude-generated testing checklists

### 4.1 Smoke testing checklist

  -----------------------------------------------------------------------
  ID                      Test                    Expected result
  ----------------------- ----------------------- -----------------------
  S-1                     Open the application    The login page loads
                          URL.                    and displays the
                                                  required fields and
                                                  Login button.

  S-2                     Log in with             The user reaches
                          `standard_user` /       `/inventory.html` and
                          `secret_sauce`.         the Products page is
                                                  displayed.

  S-3                     Check the product       Six products are
                          listing.                displayed with an
                                                  image, name,
                                                  description, price and
                                                  Add to cart button.

  S-4                     Add one product to the  The button changes to
                          cart.                   Remove and the cart
                                                  badge displays 1.

  S-5                     Open the cart and click The cart displays the
                          Checkout.               selected item and its
                                                  price, and the checkout
                                                  page opens.

  S-6                     Enter checkout details, The overview displays
                          click Continue, then    the item and total, and
                          Finish.                 the completion page
                                                  displays "Thank you for
                                                  your order."
  -----------------------------------------------------------------------

### 4.2 Sanity testing checklist

**Context:** Run a focused check after a login-related bug fix.

  ---------------------------------------------------------------------------------------------------------------
  ID                      Test                    Expected result
  ----------------------- ----------------------- ---------------------------------------------------------------
  SN-1                    Log in with valid       The Products page is displayed.
                          credentials.            

  SN-2                    Log in with a wrong     The error message
                          password.               `Username and password do not match any user in this service`
                                                  is displayed.

  SN-3                    Log in with             The message `Sorry, this user has been locked out.` is
                          `locked_out_user`.      displayed.

  SN-4                    Submit both fields      The Username is required and Password is required validation
                          empty, then submit with messages appear in the respective cases.
                          only the username       
                          entered.                

  SN-5                    After a failed login    Login succeeds and the Products page is displayed.
                          attempt, enter correct  
                          credentials.            
  ---------------------------------------------------------------------------------------------------------------

### 4.3 Regression testing checklist

**Context:** Run after a cart-related change to check that previously
working functionality still works.

  ---------------------------------------------------------------------------
  ID                      Test                    Expected result
  ----------------------- ----------------------- ---------------------------
  R-1                     Log in with             The user returns to the
                          `standard_user`, then   login page.
                          log out.                

  R-2                     Attempt login with      An error is displayed and
                          invalid credentials.    the user is not logged in.

  R-3                     Try each sorting        The product list is
                          option: Name A to Z,    reordered correctly for
                          Name Z to A, Price low  each option.
                          to high and Price high  
                          to low.                 

  R-4                     Open a product detail   The correct product details
                          page, then click Back   are shown and the user can
                          to products.            return to the product
                                                  listing.

  R-5                     Add three products.     The cart badge displays 3
                                                  and the selected products
                                                  show Remove buttons.

  R-6                     Remove one product from The cart badge and
                          the inventory page and  remaining cart items are
                          another from the cart.  updated correctly.

  R-7                     Click Continue Shopping The cart contents remain
                          and then return to the  unchanged.
                          cart.                   

  R-8                     Complete checkout with  The order summary shows
                          two items, and also try item prices, tax and total,
                          submitting checkout     and the order can be
                          with an empty First     completed. An empty First
                          Name.                   Name should produce
                                                  `First Name is required`.
  ---------------------------------------------------------------------------

### 4.4 Review of Claude's checklists

-   **Smoke checklist:** The six checks cover the main end-to-end flow
    from login through checkout. They are suitable for a quick check of
    critical functionality after a new build.
-   **Sanity checklist:** The five checks are focused on login behaviour
    and validation. SN-5 is useful because it checks whether a user can
    log in successfully after a failed attempt.
-   **Regression checklist:** The checks cover login, sorting, product
    details, cart operations and checkout. R-8 combines two separate
    scenarios---successful checkout and empty First Name
    validation---and would be clearer if split into two test cases. The
    order summary should also be checked for subtotal, tax and total
    separately.
-   **Test data note:** `problem_user` and `error_user` may have
    intentionally unusual behaviour on Sauce Demo. Use the standard
    account for ordinary expected-behaviour checks unless the test
    specifically targets those accounts.
-   **Requirement note:** Sauce Demo is a practice application and does
    not provide formal acceptance criteria for this assignment. Expected
    results are based on the application's observed behaviour.

### 4.5 Smoke testing vs. sanity testing --- my explanation

Smoke Testing is performed after a new build or deployment to verify
that the application's core functionalities are working properly. It
helps determine whether the build is stable enough for further testing.

Sanity Testing is performed after a specific bug fix or minor change to
verify that the fix works correctly and related functionality is not
affected. If the fix fails, we can send it back to the development team
without wasting time on further testing.

------------------------------------------------------------------------

## 5. Exploratory testing

### 5.1 Manual exploratory testing findings

The application was explored manually, focusing on checkout, cart
behaviour, browser navigation and session handling.

  --------------------------------------------------------------------------------------------------------------------------------
  \#                Area / action     Actual observation                                                         Assessment
  ----------------- ----------------- -------------------------------------------------------------------------- -----------------
  1                 Try to checkout   The Overview page showed no items and an item total, tax and total of      Potential issue:
                    with an empty     \$0.00. Finish was available, and the order completion page displayed      the application
                    cart.             "Thank you for your order!" and "Generate PDF order".                      allows an empty
                                                                                                                 order to be
                                                                                                                 completed. No
                                                                                                                 formal
                                                                                                                 requirement was
                                                                                                                 available, so
                                                                                                                 this is not
                                                                                                                 labelled a
                                                                                                                 confirmed defect.

  2                 Use the browser   The previous page appeared.                                                No unexpected
                    Back button                                                                                  behaviour
                    during checkout.                                                                             observed in this
                                                                                                                 basic check.

  3                 Refresh during    After refresh, the Checkout: Your Information page remained displayed.     No unexpected
                    Checkout: Your                                                                               behaviour
                    Information.                                                                                 observed.

  4                 Remove a product  The product was removed and the Inventory page showed Add to cart again.   Works as
                    from the cart.                                                                               expected.

  5                 Dismiss a login   The error message disappeared.                                             Works as
                    error using X.                                                                               expected.

  6                 Submit the        A validation error appeared.                                               Works as
                    checkout form                                                                                expected.
                    with required                                                                                
                    information                                                                                  
                    missing.                                                                                     

  7                 Check product     Sorting worked for the available options. Sorting is available on the      Works as
                    sorting.          Inventory page, not the Cart page.                                         expected.

  8                 Log out and use   The application displayed                                                  Expected
                    browser Back to   `Epic sadface: You can only access '/cart.html' when you are logged in.`   protected-page
                    access Cart.                                                                                 behaviour.
  --------------------------------------------------------------------------------------------------------------------------------

### 5.2 Claude's three exploratory testing ideas

The following ideas were generated by Claude and then used to guide
additional exploration.

#### Idea 1 --- Break the checkout flow with browser navigation

**Charter:** Explore what happens when the user moves backwards,
forwards, or sideways during checkout.

**Actions:** 1. Add two items to the cart and start checkout. On the
Overview page (`/checkout-step-two.html`), click browser Back twice,
then Forward twice. 2. On the Overview page, edit the URL directly to
`/checkout-step-one.html`, then to `/cart.html`, and return using the
Forward button. 3. Finish an order, then press browser Back until the
Overview page appears again. Click Finish a second time. 4. Try opening
`/checkout-complete.html` directly from the cart without completing the
form.

**Unexpected behaviour to look for:** - Checkout details disappearing or
remaining in a stale state. - Incorrect items or totals after browser
navigation. - Access to the Thank You page without a completed order. -
A second order being accepted after the first order is finished, or the
cart not being emptied. - Blank pages, broken layouts or errors when
revisiting pages through browser history.

**Additional test results:**

  ---------------------------------------------------------------------------
  Action                      Actual observation      Assessment
  --------------------------- ----------------------- -----------------------
  Back twice, then Forward    Returned to the         No issue observed.
  twice from Overview.        Overview page. Products 
                              and totals were         
                              unchanged.              

  Open                        Checkout: Your          Direct navigation was
  `/checkout-step-one.html`   Information page        allowed.
  directly.                   appeared.               

  Open `/cart.html` directly. Cart page appeared with Direct navigation was
                              the two existing        allowed while logged
                              products.               in.

  Finish an order, use        The first Finish        Potential issue: an
  browser Back/Forward to     completed the order and empty order can be
  return to the empty-cart    emptied the cart. After completed again through
  Overview, then click Finish navigating              browser history.
  again.                      back/forward, the       
                              empty-cart checkout     
                              could be completed      
                              again. The second       
                              Finish displayed the    
                              Thank You page again.   

  Open                        The Thank You page      Potential
  `/checkout-complete.html`   appeared directly.      issue/observation: the
  directly after returning                            completion page is
  Home.                                               directly accessible by
                                                      URL without completing
                                                      a new order.
  ---------------------------------------------------------------------------

#### Idea 2 --- Manipulate the cart across tabs and during checkout

**Charter:** Explore cart consistency when the cart changes in a place
the checkout flow does not expect.

**Actions:** 1. Log in on Tab A and add two items. Open the site in Tab
B in the same browser. 2. On Tab B, remove one item and add a different
one. Do not refresh Tab A. 3. On Tab A, continue to checkout and compare
the Overview items and total with Tab B. 4. With Overview open in Tab A,
add another item in Tab B, then click Finish in Tab A. 5. Rapidly
double-click Add to cart and Remove on one product, then click Add and
open the cart quickly.

**Unexpected behaviour to look for:** - The cart badge, cart page and
Overview page disagreeing about items or totals. - An order completing
with items that differ from what Overview showed. - An incorrect cart
badge count. - Duplicate items or an Add/Remove button state that does
not match the cart contents.

**Additional test results:**

  -----------------------------------------------------------------------
  Action                  Actual observation      Assessment
  ----------------------- ----------------------- -----------------------
  Open Tab B while Tab A  Tab B initially showed  Both tabs could access
  is logged in.           the login page. After   the same cart after
                          logging in again, Tab B logging in.
                          showed the same two     
                          cart items.             

  Remove one item and add Tab A's cart reflected  Cart page data appeared
  another in Tab B.       the changes without a   synchronized across
                          manual refresh.         tabs.

  Open Overview in Tab A, Tab A's Overview did    Observation: Overview
  then add another item   not update              can show stale data
  in Tab B.               automatically. After    until refreshed.
                          refreshing Tab A, the   
                          updated cart data       
                          appeared.               

  Finish in Tab A without The order completed and Observation: completion
  refreshing after the    the Thank You page      page provides no
  cart changed in Tab B.  appeared. That page did item/quantity summary.
                          not show the purchased  
                          product count or item   
                          list, so the exact      
                          completed contents      
                          could not be confirmed  
                          from that page.         

  Rapidly double-click    Not applicable to the   Not tested as a
  Add to cart / Remove to normal UI: each product duplicate-quantity
  create duplicate        has an Add to cart /    scenario because the
  products.               Remove toggle, and      interface does not
                          there is no quantity    provide that
                          increment control.      capability.
  -----------------------------------------------------------------------

#### Idea 3 --- Test session handling with logout, expired access and tampered state

**Charter:** Explore how the app treats the session and the cart when
authentication changes unexpectedly.

**Actions:** 1. Log in, add an item, log out, then press browser Back
and try to use Products and Cart. 2. Log in again and check whether the
earlier cart item remains. 3. In a fresh private window, open
`/inventory.html` and `/cart.html` without logging in. 4. On the cart
page, use DevTools **Application \> Cookies** (and Local/Session
Storage) to delete the `session-username` cookie. Then click Checkout or
Continue Shopping. 5. In two tabs, log out in Tab B and then try to add
an item or check out in Tab A.

**Unexpected behaviour to look for:** - Protected pages remaining usable
after logout or being reachable through browser Back. - Access to
inventory or cart pages without login. - The cart retaining items after
logout and login. - Actions in Tab A succeeding after the session ended
in Tab B, or an unhandled error instead of a login redirect.

**Additional test results:**

  ---------------------------------------------------------------------------------------------------------------------------------------
  Action                  Actual observation                                                                      Assessment
  ----------------------- --------------------------------------------------------------------------------------- -----------------------
  Log out in Tab B, then  Add to cart still worked in Tab A. When Cart was clicked, the app redirected to the     Observation: the
  try Add to cart in Tab  login page and displayed an error.                                                      already-open Inventory
  A without refreshing.                                                                                           page allowed an action
                                                                                                                  after logout, but
                                                                                                                  protected Cart access
                                                                                                                  was blocked.

  Log in again after      The earlier cart item was still present.                                                Cart data persisted
  logout.                                                                                                         across logout/login.

  Open `/inventory.html`  The app displayed                                                                       Protected access
  in a private window     `Epic sadface: You can only access '/inventory.html' when you are logged in.`           blocked as expected.
  without login.                                                                                                  

  Open `/cart.html` in a  The app displayed the corresponding login-required error.                               Protected access
  private window without                                                                                          blocked as expected.
  login.                                                                                                          

  Delete the              The app displayed                                                                       Session validation
  `session-username`      `Epic sadface: You can only access '/checkout-step-one.html' when you are logged in.`   blocked checkout as
  cookie and click                                                                                                expected.
  Checkout.                                                                                                       
  ---------------------------------------------------------------------------------------------------------------------------------------

### 5.3 Comparison: manual findings and Claude's ideas

Claude's suggestions helped extend the initial exploratory checks into
browser-history navigation, multi-tab cart consistency and session
handling.

-   The browser-navigation idea revealed that an empty-cart checkout
    could be completed again after returning through browser history. It
    also showed that the completion page could be opened directly by
    URL.
-   The multi-tab idea revealed that cart changes could appear on the
    Cart page in another tab, while an already-open Overview page could
    remain stale until refreshed.
-   The session-handling idea confirmed that protected pages were
    blocked when opened without a valid login or after deleting the
    session cookie. It also revealed that an already-open Inventory page
    could still allow Add to cart after logout in another tab, even
    though Cart access was blocked.

Because Sauce Demo is a practice website without published requirements
for these behaviours, the findings described as potential issues are
observations that would need confirmation against formal requirements
before being reported as confirmed defects.

------------------------------------------------------------------------

## 6. Conclusion

This assignment covered functional and non-functional testing, black-box
testing, smoke testing, sanity testing, regression testing and
exploratory testing.

Claude-generated test cases and checklists provided additional test
ideas, but the expected results and assumptions needed review. Manual
exploratory testing also identified behaviours worth investigating
further, particularly empty-cart order completion, browser-history
checkout behaviour and multi-tab cart consistency.

**Overall lesson:** AI-generated test cases are useful starting points,
but a tester must validate them against the application's actual
behaviour and available requirements.

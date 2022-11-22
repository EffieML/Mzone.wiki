## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to Mzone home page.
      * So that I can easily log out to keep my information secure.

## Products 
### Create Product

* As a logged in user, I want to be able to create a new product.
  * When I click the add new product button on "My product" page:
    * I can fill our and create a new product.

### Viewing Product

* Without login, When I'm on the `/products` page:
  * I want to be able to view all products from Mzone.
* Without login, When I'm on the `/products/:id` page:
  * I want to be able to view a specific product from Mzone.
* As a logged in user, I want to be able to view all products I posted.
  * When I'm on the `/users/:id/products` page:
    * I can view all products I posted and manage them. 

### Updating Product

* As a logged in user, I want to be able to edit my products.
  * When I'm on the `/users/:id/products` page:
    * I can click "Edit" to make changes to product I have posted.
      * I can update the name, category, brand, price, etc. for my product.

### Deleting Product

* As a logged in user, I want to be able to delete my products.
  * When I'm on the `/users/:id/products` page:
    * I can click "Delete" to make changes to product I have posted.
      * I can remove my product.

## Shopping Carts

### Create - add items to my shopping cart

* As a logged in user, I want to be able to add products to my shopping cart.
  * When I click the add to cart button on product page.

### Viewing Shopping Cart

* As a logged in user, I want to be able to view my shopping cart products.
  * When I'm on the `/cart` page:
    * I can view all products I added in my shopping cart. 

### Updating Shopping Cart

* As a logged in user, I want to be able to edit my shopping cart.
  * When I'm on the `/cart` page:
    * I can click "Edit" to make changes to product I added.
      * I can update the quantity for the product.

### Deleting Product in Shopping Cart

* As a logged in user, I want to be able to delete product in cart.
  * When I'm on the `/cart` page:
    * I can click "Delete" to make changes to product I added.
      * I can remove specific product in my shopping cart.

## Orders

### Create New Order

* As a logged in user, I can place an order.
  * When I am on the `/cart` page: 
     * I can click checkout button to place an order.

### Viewing Order History

* As a logged in user, I want to be able to view my orders history.
  * When I'm on the `/users/:id/orders` page:
    * I can view all orders I purchased previously. 

### Updating Order

* As a logged in user, I want to be able to edit my order within certain time frame.
  * When I'm on the `/users/:id/orders` page:
    * I can click "Edit" to make changes to the products in my order.
      * I can update the quantity for the product or remove the product.

### Deleting/Canceling Order

* As a logged in user, I want to be able to cancel my order within certain time frame.
  * When I'm on the `/users/:id/orders` page:
    * I can click "Cancel order" to make changes to my order.
      * I can cancel my order.

## Reviews

### Create New Review

* As a logged in user, I want to be able to post review for product I purchased.
  * When I am on the `/products/:id` page: 
     * I can click leave a review button to add my review.

### Viewing Product Reviews

* Without logged in, I want to be able to view all products' reviews.
  * When I'm on the `/products/:id` page:
    * I can view all reviews for this product. 

### Updating My Review

* As a logged in user, I want to be able to edit my reviews.
  * When I'm on the `/reviews` page:
    * I can click "Edit" to make changes to the reviews I posted.
      * I can change the review or add follow-up review for the product.

### Deleting My Review

* As a logged in user, I want to be able to remove my reviews.
  * When I'm on the `/reviews` page:
    * I can click "delete" to make changes to the reviews I posted.
      * I can remove my review.

## Search (bonus)

### Search Products

* Without logged in, I want to be able to search product based on their keyword.
  * On any Mzone page: 
     * I can use keyword to search products in the search bar.

## Category (bonus)

### Review Products by Category

* Without logged in, I want to be able to review products based on different category.
  * On any Mzone page: 
     * I can select different category tab to review related products.

## Favorite (bonus)

### Add Products to My Favorite List

* As a logged in user, I want to be able to add products to my favorite list.
  * On product page: 
     * I can click add favorite (heart) to add products to my favorite list.
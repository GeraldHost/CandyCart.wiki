Filters are used in Candy Cart to modify plugin values to suit your implementation

### Cart Filters

The cart tax percentage can be modified using the candy_tax_percentage filter. Default value is 0. 
```php
add_filter('candy_tax_percentage', function(){
   return 0.2; // 20% tax
});
```

The cart shipping cost can be modified using the candy_shipping_cost filter. Default value is 0. 
```php
add_filter('candy_shipping_cost', function(){
   return 200; // £2.00 flat rate
});
``` 
BETA note: we will be adding dynamic shipping rates soon!

### Product Filters
The product post type can be changed using the candy_set_product_post_type filter. Default value is post
```php
add_filter('candy_set_product_post_type', function(){
   return 'products'; // changes the product post type to 'products'
});
```
The product price field can be changed using the candy_set_product_price_field filter. Default value is price.
```php
add_filter('candy_set_product_price_field', function(){
   return 'product-price'; // changes the product post type to 'product-price'
});
```
The product qty field can be changed using the candy_set_product_qty_field filter. Default value is price.
```php
add_filter('candy_set_product_qty_field', function(){
   return 'product-qty'; // changes the product post type to 'product-qty'
});
```
### Orders
Required customer fields can be modified by using the candy_customer_fields filter. Default value is:
```php
['customer_email', 'customer_name']
```

```php
add_filter('candy_customer_fields', function(){
   return ['customer_name', 'customer_email', 'customer_lname'];
});
```
The same can be done for the required order fields using candy_order_fields. Default is:
```php
['shipping_address', 'shipping_address_1', 'shipping_address_2', 'shipping_postcode']
```

```php
add_filter('candy_order_fields', function(){
   return ['shipping_address', 'shipping_address_1', 'shipping_address_2', 'shipping_postcode', 'country'];
});
```
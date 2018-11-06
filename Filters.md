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
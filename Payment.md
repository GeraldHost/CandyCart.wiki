BETA note: Stripe default integration coming soon!

To charge your users you will need to hook into the candy_order_charge action.

The action doesn't need to return anything but it should throw an exception if there is an error.

```php
add_action('candy_order_charge', function(){
    // charge the customer

    // is there an error?
    throw new Exception('Something went wrong');
});
```
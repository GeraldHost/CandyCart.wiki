Candy Cart provides a number of endpoints so you can interact with the cart using good ol JS.

### Endpoints
Add product to cart. Qty can be provided as a positive or negative value. 
```
curl wp-admin/admin-ajax.php?\
    action=candy_add_to_cart\
    &id={postId}\
    &qty={qty}
```

Add product to cart
```
curl wp-admin/admin-ajax.php?\
    action=candy_remove_from_cart\
    &id={postId}
```
Get the cart
```
curl wp-admin/admin-ajax.php?\
    &action=candy_get_cart
```
### Response
```json
{
    "status" : "ok",
    "message" : "response message",
    "data" : []
}
```
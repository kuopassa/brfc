# brfc

Generates a 12-character BRFC identifier from a title, author and version in PHP.

```php
$id = brfcID('BRFC Specifications', 'andy (nChain)', '1');
# 57dd1f54fc67
```

Run `php brfc.php` to compare three generated IDs with their expected values. To use the function elsewhere, copy `brfcID()` alone. Including the whole file also runs the examples.

Based on [moneybutton/brfc](https://github.com/moneybutton/brfc).

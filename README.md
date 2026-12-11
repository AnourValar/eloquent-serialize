# Serialization for Eloquent's QueryBuilder
Supports: Laravel 6 - Laravel 13

## Installation

```bash
composer require anourvalar/eloquent-serialize
```


## Usage

### Serialize
```php
$package = \EloquentSerialize::serialize(
    \App\User::query()
        ->with('userPhones')
        ->where('id', '>', '10')
        ->limit(20)
);
```

### Unserialize
```php
$builder = \EloquentSerialize::unserialize($package);

foreach ($builder->get() as $item) {
    // ...
}
```


## Security

`unserialize()` is for packages that your own application has created with `serialize()` and kept in a trusted place: a queue, the database, the cache, a server-side session.

**Never pass a value that a client can change** (request input, cookie, header, form field, URL). The package is a string in PHP's `serialize` format, and it defines the model class and the SQL of the query. A crafted string leads to arbitrary code execution (PHP object injection) and to arbitrary queries against your database.

If a package has to pass through a client, encrypt it, so that the client can neither read nor change it:

```php
// to the client
$token = \Crypt::encryptString(\EloquentSerialize::serialize($builder));

// back from the client
$builder = \EloquentSerialize::unserialize(\Crypt::decryptString($token));
```

## Cookie
--------

### Usage
 * functions
```javascript
  Cookie.set(key, value, expire days); // set data into cookie.
  Cookie.get(key);                     // get value from cookie by key.
  Cookie.delete(key);                  // delete value from cookie by key.
```

 * Example
```javascript
  Cookie.set('naver', {
      basic: 'wever',
      include: ['jeong'],
      exclude: ['yeon', 'lee'] }
      , 365
     };
  document.write(Cookie.get('naver')); // return object.
  Cookie.delete('naver');
```
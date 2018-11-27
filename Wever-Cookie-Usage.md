## Wever Cookie
--------

### Usage
 * functions
```javascript
  weverCookie.set(key, value, expire days); // set data into cookie.
  weverCookie.get(key);                     // get value from cookie by key.
  weverCookie.delete(key);                  // delete value from cookie by key.
```

 * Example
```javascript
  weverCookie.set('naver', {
        basic: 'wever',
        include: ['jeong'],
        exclude: ['yeon', 'lee'] }
        , 365
       };
  document.write(weverCookie.get('naver')); // return object.
  weverCookie.delete('naver');
```
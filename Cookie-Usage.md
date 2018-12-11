## Cookie
--------

### Usage
 * functions
```javascript
  Cookie.set(key, value);   // set data into cookie.
  Cookie.get();             // get value from cookie.
  Cookie.delete(key);       // delete value from cookie by key.
```

 * Example
```javascript

  Cookie.set('history', {
      naver: ['query1', 'query2', 'query3'],
      google: ['query1'],
      youtube: ['query1', 'query2'] }
     };

  /*
   * return object as, 
   * { 
   *   naver: ['query1', 'query2', 'query3'],
   *   google: ['query1'],
   *   youtube: ['query1', 'query2'] 
   * }
   */
  Cookie.get();

  Cookie.delete('history');
```
## Authorization Tokens
Most of the more interesting Magento2 API endpoints require an 'access token'.  For example, if you want to get orders, that data is protected by an 'access token'.  If you know the Magento2 base URL, admin username and admin password, you can generate a token with the following curl command:
```
curl -X POST "base_magento_url/index.php/rest/V1/integration/admin/token"\
 -H "Content-Type:application/json"\
 -d '{"username": "admin_username", "password": "admin_password"}'
```
The access token is an alphanumeric string.  Here is an example: `0qnh0gvypwximf6alrrw516uho2vop7g`.  You can use the `token` in a curl command like this (replace `token` with your token):
```
curl -X "GET" "base_magento_url/rest/V1/customers/search?searchCriteria=''"\
 -H "Authorization: Bearer token"
```
When a new magento object is created, the magento2-client package requires the three pieces of information:
* url
* username
* password 

Like this:
```
const Magento = require('magento2-client');
var magento = new Magento(url, username, password, {});
```
After I made the new object, I wanted to use it right away.  If I tried to get the token in the initialization, I needed a way to figure out when it was done--either by callback or promise….blech.  Can you imagine?

With callback:
```
var magento;
createMagento(url, username, password, {}, function(err, data) {
  if (err) {
    // TODO handle error
  }
  magento = data;
  … more code to use magento
}
```
Yuck.  Using promises would be equally awful:
```
var magento;
var promise = createMagento(url, username, password, {});
promise.then(data => {
  magento = data;
  … more code to use magento
}
```
So, I decided to handle the getting the token inside the magento2-client.  If you look in magento2.js at `Magento2.prototype.request`, you will see:
```
self.getTokenCallback(function (err) {
```
or:
```
return self.getTokenPromise ().then(() => {
```
Both `getTokenCallback` and `getTokenPromise` check to see if there is a params.token on the magento object.  If there is, it simply returns or resolves the promise.  If not, it will request the token from Magento and save it.

So, all requests have the overhead of checking to see if there is a token on the object.

# Postman
* [Postman Tricks and Tips](https://www.postman.com/praveendvd-public/workspace/postman-tricks-and-tips/)
## Tricks Explaining (How To)
### Run request in loop by previous request response (my solve)
0. CREATE COLLECTION

1st request in collection
<details>
  <summary>Tests section</summary>

```JavaScript
let res = pm.response.json(); // Array of objects
if (res.length) {
    pm.collectionVariables.set('response', res);
    pm.collectionVariables.set('idx', 0);
}
```
</details>

2nd request in collection
<details>
  <summary>Pre-request Script section</summary>

```JavaScript
let idx = pm.collectionVariables.get('idx');
let res = pm.collectionVariables.get('response');
if (idx > -1 && idx < res.length) {
    pm.collectionVariables.set('response-some-field', res[idx].some_field);
    pm.collectionVariables.set('idx', ++idx);
    postman.setNextRequest(pm.info.requestId);
}
```
</details>
<details>
  <summary>Tests section</summary>

```JavaScript
let idx = pm.collectionVariables.get('idx');
let res = pm.collectionVariables.get('response');
if (idx > -1 && idx >= res.length)
    postman.setNextRequest(null);
```
</details>

then Run collection and select needed requests only (our 1st and 2nd in example)
***
# For Browsers
## For Devs REST API Test
* [HoppScotch (aka Web Postman)](https://hoppscotch.io/), [GitHub Repo](https://github.com/hoppscotch/hoppscotch)
* [HoppScotch Chrome Ext](https://chrome.google.com/webstore/detail/hoppscotch-browser-extens/amknoiejhlmhancpahfcfcfhllgkpbld)
* [HoppScotch Firefox Ext](https://addons.mozilla.org/en-US/firefox/addon/hoppscotch/)
## Chrome
* [Advanced REST client (Chrome)](https://chrome.google.com/webstore/detail/advanced-rest-client/hgmloofddffdnphfgcellkdfbfbjeloo)
* [Talend API Tester - Free Edition](https://chrome.google.com/webstore/detail/talend-api-tester-free-ed/aejoelaoggembcahagimdiliamlcdmfm)
## Firefox
* [RESTClient, a debugger for RESTful web services.](https://addons.mozilla.org/en-US/firefox/addon/restclient/)
* [RESTED](https://addons.mozilla.org/en-US/firefox/addon/rested/)

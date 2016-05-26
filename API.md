For the extensive docs on all the available operations please visit:
[eToken-Standard-Token-API](https://github.com/Ambisafe/etoken-docs/wiki/eToken-Standard-Token-API)

In order to send OD you need to initialize an [OpenDollar contract](https://github.com/OpenDollar/opendollar/wiki/OpenDollar-Smart-Contract) interface, and then perform function `transfer(to, value);`.

Here is an example JavaScript code that will send 1.00 OD to `0xe176d196224fbf33d779f4a6275dcc31f3071f23` address:
```js
openDollar.transfer('0xe176d196224fbf33d779f4a6275dcc31f3071f23', 1.00*10000, {from: eth.account[0], gasPrice: '20000000000', gas: '50000'}, function(err, tx) { console.log(err, tx); });
```

Here is an example JavaScript code that will return balance of the `0xe176d196224fbf33d779f4a6275dcc31f3071f23` address:
```js
openDollar.balanceOf('0xe176d196224fbf33d779f4a6275dcc31f3071f23', function(err, tx) { console.log(tx.div(10000).valueOf()); });
```

Here is an example JavaScript code that will send 12.38 OD to `ODLOPDLCLIENT000` ICAP:
```js
openDollar.transferToICAP(web3.eth.iban.fromBban('ODLOPDLCLIENT000').toString(), 123800, {from: eth.account[0], gasPrice: '20000000000', gas: '70000'}, function(err, tx) { console.log(err, tx); });
```
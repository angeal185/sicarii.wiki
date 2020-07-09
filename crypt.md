# Crypt

sicarii has its own built in crypto utilities

```js
 const { crypt } = require('sicarii/main');
```

#### crypt.hmac

crypt.hmac can be used to sign or validate data using a hmac

* `config.crypt.hmac` contains a list of default options which must be valid to nodejs


#### crypt.hmac.sign()

```js

/**
 *  @crypt.hmac.sign(data, secret)
 *
 *  @param {string} data ~ hmac data
 *  @param {string} secret ~ hmac secret | optional | fallback to config.crypt.hmac.secret
 **/

 const { server, router, crypt } = require('sicarii/main');

 let sig = crypt.hmac.sign('data', 'secret');

 console.log(sig)


```

#### crypt.hmac.verify()

```js

/**
 *  @crypt.hmac.verify(data, sig, secret)
 *
 *  @param {string} data ~ hmac data
 *  @param {string} sig  ~ hmac sig to compare
 *  @param {string} secret ~ hmac secret | optional | fallback to config.crypt.hmac.secret
 **/

 const { server, router, crypt } = require('sicarii/main');

 let sig = crypt.hmac.sign('data', 'secret');

 console.log(
   crypt.hmac.verify('data', sig, 'secret')
 )
 // true


```


#### crypt.pbkdf2()

crypt.pbkdf2 provides a sync/async Password-Based Key Derivation Function 2 implementation

* `config.crypt.pbkdf2` contains a list of default options which must be valid to nodejs

```js

/**
 *  @crypt.pbkdf2(secret, salt, len, callback)
 *
 *  @param {string|Buffer|TypedArray|DataView} secret ~ data to use in kdf
 *  @param {string|Buffer|TypedArray|DataView} salt  ~ salt to use in kdf
 *  @param {number} len ~ output length
 *  @param {function} callback ~ optional | no callback for Sync | function(err,res)
 **/

 const { server, router, crypt } = require('sicarii/main');

 // sync
 let res = crypt.pbkdf2('data', 'secret', 32);

 console.log(
   res
 )

 // async
 crypt.pbkdf2('data', 'secret', 32, function(err,res){
   console.log(res)
 });

```

#### crypt.scrypt()

crypt.scrypt provides a sync/async Password-Based Key Derivation Function implementation

* `config.crypt.scrypt` contains a list of default options which must be valid to nodejs

```js

/**
 *  @crypt.scrypt(secret, salt, len, callback)
 *
 *  @param {string|Buffer|TypedArray|DataView} secret ~ data to use in kdf
 *  @param {string|Buffer|TypedArray|DataView} salt  ~ salt to use in kdf
 *  @param {number} len ~ output length
 *  @param {function} callback ~ optional | no callback for Sync | function(err,res)
 **/

 const { server, router, crypt } = require('sicarii/main');

 // sync
 let res = crypt.scrypt('data', 'secret', 32);

 console.log(
   res
 )

 // async
 crypt.scrypt('data', 'secret', 32, function(err,res){
   console.log(res)
 });

```

#### crypt.jwt

crypt.jwt can be used to generate or verify json web tokens

* `config.crypt.jwt` contains a list of default options which must be valid to nodejs
* `config.crypt.jwt.encode` use hex/base64 encoding for jwt
* `config.crypt.jwt.secret` is the secret used to hmac your jwt data
* `config.crypt.jwt.digest` valid nodejs digest to use
* `config.crypt.jwt.header` jwt header includes
* `config.crypt.jwt.claims` jwt public claims
* you can add extra default plublic claims to `config.crypt.jwt.claims`
* `config.crypt.jwt.claims.exp` is a `mandatory` time till expires in milliseconds
* `config.crypt.jwt.claims.nbf` is a `optional` time before valid in milliseconds

* `config.crypt.jwt.claims.exp` is mandatory, all other  added are optional

* `config.crypt.jwt.claims.iat` is automatically generated

#### crypt.jwt.sign()

```js

/**
 *  @crypt.jwt.sign(data, callback)
 *
 *  @param {object} data ~ extra claims to be added to jwt
 *  @param {function} callback ~ optional | function(err,res)
 **/

 const { server, router, crypt } = require('sicarii/main');


 // optional private claims ~ empty object for no extra claims {}
 let jwt_private = {
   name: 'some name',
   age: 999
 }

 // sync
 let sig = crypt.jwt.sign(jwt_private)

 console.log(sig)
 // returns valid jwt || null for error


 // async
 crypt.jwt.sign(jwt_private, function(err,sig){
   if(err){console.log(err)}
   console.log(sig)
 })

```


#### crypt.jwt.verify()

```js

/**
 *  @crypt.jwt.verify(sig, callback)
 *
 *  @param {string} sig ~ jwt data to be verified
 *  @param {function} callback ~ optional | function(err,res)
 **/

 const { server, router, crypt } = require('sicarii/main');

 // optional private claims ~ empty object for no extra claims {}
 let jwt_private = {
   name: 'some name',
   age: 999
 },
 sig = crypt.jwt.sign(jwt_private); // test jwt

 //sync
 console.log(crypt.jwt.verify(sig))
 // returns null for error || false for invalid, expired or nbf || jwt obj for pass

 //async
 crypt.jwt.verify(sig, function(err,is_valid){
   if(err){return console.error(err)}
   if(is_valid){
     console.log(is_valid);
    //jwt obj for pass
  } else {
    //invalid jwt
  }
 })

```

#### encryption

* encrypt/decrypt settings can be configured at `config.encryption`
* `config.encryption.modes` includes `gcm|cbc|ccm|ctr|cfb|cfb1|cfb8|ocb|ofb`
* `config.encryption.cipher` includes `aes|aria|camellia`
* `config.encryption.bit_len` includes `128|192|256`
* `config.encryption.iv_len` is the accepted iv length for your options
* `config.encryption.tag_len` is the accepted auth-tag length for your mode | if needed
* `config.encryption.encode` encoding of your secret and encrypted data

* be aware that most of the different modes require you to alter other options.

#### crypt.encrypt()

encrypt data

```js

/**
 *  @crypt.encrypt(data, secret, callback)
 *
 *  @param {string|buffer} data ~ data to be encrypted
 *  @param {string} secret ~ correctly encoded encryption key
 *  @param {function} callback ~ optional | function(err,res)
 **/

 const { server, router, crypt } = require('sicarii/main');

 let data = 'test', // data to be encrypted
 secret = crypt.keygen(); // generate new secure encryption key

 // sync
 let ctext = crypt.encrypt(data,secret);
 console.log(ctext)
 // encrypted data || undefined if error

 //async
 crypt.encrypt(data, secret, function(err,res){
   if(err){return console.error(err)}
   console.log(ctext)
   // encrypted data
 });
```


#### crypt.decrypt()

decrypt encrypted data

```js

/**
 *  @crypt.decrypt(data, secret, callback)
 *
 *  @param {string|buffer} data ~ data to be decrypted
 *  @param {string} secret ~ correctly encoded encryption key
 *  @param {function} callback ~ optional | function(err,res)
 **/

 const { server, router, crypt } = require('sicarii/main');

 let data = 'test',
 secret = crypt.keygen(),
 ctext = crypt.encrypt(data,secret); // encrypted data


 //sync
let ptext = crypt.decrypt(ctext, secret);
console.log(ptext)
// test || undefined for error

 //async
 crypt.decrypt(ctext, secret, function(err,ptext){
   if(err){return console.error(err)}
   console.log(ptext)
   // test || undefined for error
 });
```

#### crypt.keygen()

create an encryption key to be used for encryption and decryption

* `config.encryption.secret_len` the correct key length for your encryption
* `config.encryption.iterations` pbkdf2 iterations for creating secure key
* `config.encryption.digest` hash digest used for creating secure key
* `config.encryption.settings.encode` encoding for key/encryption

* a generated key can be manually added to `config.encryption.secret` for access via `app.config`

```js

 const { server, router, crypt } = require('sicarii/main');


 let secret = crypt.keygen();

 console.log(secret);


```

#### crypt.rnd()

create random bytes

```js
/**
 *  @crypt.rnd(data, secret, callback)
 *
 *  @param {number} len ~ length
 *  @param {string} encode ~ optional | hex/base64 | empty returns buffer
 **/

 const { server, router, crypt } = require('sicarii/main');


 let randombytes = crypt.rnd(64, 'hex');

 console.log(randombytes);


```

#### crypt.ec

* `config.crypt.ec` contains the elliptic curve defaults
* `config.crypt.ec.curve` is the ec curve used
* `config.crypt.ec.encode` is the encoding used for input and output
* `config.crypt.ec.hash` is the hash used to sign data
* `config.crypt.ec.publicKey` accepts all nodejs ec publicKey options
* `config.crypt.ec.privateKey` accepts all nodejs ec privateKey options

#### crypt.ec.create()

create elliptic curve keypair

```js
/**
 *  @crypt.ec.create(callback)
 *
 *  @param {function} callback ~ function(err,keypair)
 **/

 const { server, router, crypt } = require('sicarii/main');

 // generate ec keypair async
 crypt.ec.create(function(err, keypair){
   if(err){return console.error(err)}

   // do something with keypair
   console.log(keypair)

 })

```

#### crypt.ec.sign()

create elliptic curve signature

```js
/**
 *  @crypt.ec.sign(privateKey, data, callback)
 *
 *  @param {string} privateKey ~ encoded private key
 *  @param {string} data ~ data to sign with private key
 *  @param {function} callback ~ function(err,sig)
 **/

 const { server, router, crypt } = require('sicarii/main');


 // generate ec keypair async
 crypt.ec.create(function(err, keypair){
   if(err){return console.error(err)}

   // sign some data
   crypt.ec.sign(keypair.privateKey, 'data', function(err,sig){
     if(err){return console.error(err)}
     // signed data
     console.log(sig);

    })
 })


```

#### crypt.ec.verify()

verify data integrity

```js
/**
 *  @crypt.ec.verify(publicKey, sig, data, callback)
 *
 *  @param {string} privateKey ~ encoded private key
 *  @param {string} sig ~ data signature
 *  @param {string} data ~ data to verify with public key
 *  @param {function} callback ~ function(err,isValid)
 **/
 const { server, router, crypt } = require('sicarii/main');

 let data = 'test data'
 // generate ec keypair async
 crypt.ec.create(function(err, keypair){
   if(err){return console.error(err)}

   // sign some data
   crypt.ec.sign(keypair.privateKey, data, function(err,sig){
     if(err){return console.error(err)}

     // verify some data against sig
     crypt.ec.verify(res.publicKey, sig, data, function(err, isValid){
       if(err){return console.error(err)}
       console.log(isValid);
       // true/false
     })

    })
 })


```
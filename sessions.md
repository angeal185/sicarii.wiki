## sessions

sicarii has its own built in easily extendable and multi-thread compatible in-memory session store.

* the same sessions are shared over all worker-threads.
* sessions in built into the Cache object
* sessions supports auth-token and ip authentication for local or remote access.
* sessions can be hosted locally or remotely.
* sessions is initiated with Cache.
* a current timestamp is added to every new session object automatically
* sessions are accessed via the `app` object
* sessions are available to the master and worker scopes


#### session api

```js

/**
 *  app.session(method, data, callback)
 *  @param {string} method ~ session data
 *  @param {object} data ~ session data
 *  @param {function} callback ~ function(err,res)
 **/


let obj = {
  id: app.uuid(),
  user: 'test',
  token: 'secret'
}

// add or update a session object with the same id
// a date timestamp is automatically added
app.session('add', obj, function(err,res){
  if(err){return console.error(err)}
  console.log(res)
});

// get a session object or automatically delete expired session
app.session('find', {user: 'test'}, function(err,res){
  if(err){return console.error(err)}
  console.log(res)
});

// delete a session object
app.session('delete', {user: 'test'}, function(err,res){
  if(err){return console.error(err)}
  console.log(res)
});

// return session collection
app.session('val', function(err,res){
  if(err){return console.error(err)}
  console.log(res)
});

// remove all expired sessions
app.session('check', function(err,res){
  if(err){return console.error(err)}
  console.log(res)
});

```


#### session extend

sessions can be easily extended via the Cache object to add your own methods like so:

```js

if(cluster.isMaster) {

  const { sync, Cache } = require('sicarii/master');


  // Cache.session_[YOUR METHOD NAME]

  // create function to reset sessions
  Cache.prototype.session_reset = function(collection, obj){
    this[collection] = [];
    return { success: true, msg: 'sessions reset' }
  }

  // create function to bulk import sessions
  Cache.prototype.session_import = function(collection, arr){
    this[collection] = arr;
    return { success: true, msg: 'sessions imported' }
  }

  // start app
  sync.init().respawn().listen(/* optional callback*/);

  // reset sessions
  app.session('reset', function(err,res){
    if(err){return console.error(err)}
    console.log(res)
    // { success: true, msg: 'sessions reset' }
  })


  let arr = [{id: 1,key: 'val'},{id: 2,key: 'val2'}];

  // bulk import sessions
  app.session('import', arr, function(err,res){
    if(err){return console.error(err)}
    console.log(res)
    //{ success: true, msg: 'sessions imported' }
  })

}
```
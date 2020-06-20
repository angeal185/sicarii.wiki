# Template engines

sicarii has the ability to render, cache and compress templates engine templates.
refer to `stream.render` for further details

* template engines can be configured at `config.template_engine`
* templates are rendered with `stream.render`
* templates use settings from `config.render`

sicarii currently supports the following engines:

#### default

 * default engine, renders html files with javascript template literals included
 * the default engine is ideal for single page apps or when you do not require extra features
 * the default engine does not require any additional installations
 * the default engine does use any unsafe/regex functions


 ```js

 router.get('/', function(stream, headers, flags){

   // send default headers and render index.html
   stream.render('index.html', {title: 'basic'})

 });

 ```

 index.html
 ```html
 <title>${title}</title>

 ```

#### nunjucks

* usage of nunjucks requires nunjucks to be pre installed
* do not set nunjucks to cache templates as this will be done by sicarii
* refer to nunjucks documentation for further details

```js

router.get('/', function(stream, headers, flags){

  // send default headers and render index.njk
  stream.render('index.njk', {title: 'basic'})

});

```

index.njk
```html
<title>{{title}}</title>

```

#### twig

* usage of twig requires twig to be pre installed
* refer to twig documentation for further details

```js

router.get('/', function(stream, headers, flags){

  // send default headers and render index.twig
  stream.render('index.twig', {title: 'basic'})

});

```

index.twig
```html
<title>{{title}}</title>

```

#### ejs

 * usage of ejs requires ejs to be pre installed
 * do not set ejs to cache templates as this will be done by sicarii
 * refer to ejs documentation for further details

```js

router.get('/', function(stream, headers, flags){

 // send default headers and render index.ejs
 stream.render('index.ejs', {title: 'basic'})

});

```

index.ejs
```html
<title><%= title %></title>

```

#### pug

 * usage of pug requires pug to be pre installed
 * do not set pug to cache templates as this will be done by sicarii
 * refer to pug documentation for further details

 ```js

 router.get('/', function(stream, headers, flags){

    // send default headers and render index.pug
   stream.render('index.pug', {title: 'basic'})

 });

 ```

 index.pug
 ```pug
 html
      head
          title #{title}

 ```

#### mustache

* usage of mustache requires mustache to be pre installed
* refer to mustache documentation for further details

```js

router.get('/', function(stream, headers, flags){
   // send default headers and render index.html with included partial
  stream.status(300)render('index.html', {
    partials: { // include mustache partials in external docs here
      user: '/partial_user.html', // path to partial relative to render dir
      years: '/partial_age.html' // path to partial relative to render dir
    },
    title: 'test title', // template vars
    name: 'jack',
    age: '999'
  })

});

```

index.html
```html
<html>
  <head>
    <title>{{title}}</title>
  </head>
  <body>
    my name is {{#name}}{{> user}}{{/name}}<br>
    i am {{#age}}{{> years}}{{/age}} years old
  </body>
</html>

```

partial_user.html
```html
<strong>{{name}}</strong>
```

partial_age.html
```html
<strong>{{age}}</strong>
```

#### extend
sicarii template engines is easily extendable

* note ~ extra template engines are currently being added to sicarii

extra engines can be manually added the following way:

* `sicarii/lib/adapters` contains templates that you can use as a base to adapt any template engine.
* clone one of the template files and rename it
* edit the cloned file to accept your template engine
* add the template engine to `config.template_engine.engines` using the same cloned files name
* duplicate `config.template_engine.default`, rename it, add your settings and enable it.


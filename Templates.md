## About
Templates are used to build dynamic paths, names, strings, etc. based on the current [connector](https://github.com/mattkrins/cdapp/wiki/Connectors) being consumed.\
CDAPP uses the [Handlebars](https://handlebarsjs.com/guide/) templating language, and as such any helpers and logic which is provided by Handlebars will be available in CDAPP templates.

### Custom Helpers
CDAPP provides a number of pre-built custom helpers which can be used.
* **upper**: {{upper 'HELLO world'}} > **HELLO WORLD**
* **lower**: {{lower 'HELLO world'}} > **hello world**
* **title**: {{title 'HELLO world'}} > **Hello World**
* **cap**: {{cap 'hello world'}} > **Hello world**
* **clean**: {{inc 'hello \n world \n'}} > **hello world**
* **inc**: {{inc '2'}} > **3**
* **grad**: {{inc '7'}} > **2029** _(if run in 2024)_
* **find**: {{find 'haystack' 'needle'}} > **false** _(true if found)_
* **rand**: {{rand 1 9}} > **5**
* **special**: {{special}} > **%** _(random character from: !?$%&*)> )_
* **word**: {{word}} > **bread** _(random word from the [dictionary](https://github.com/mattkrins/cdapp/blob/main/modules/dictionary.js))_

### Note
Handlebar templates are automatically [HTML-escaped](https://handlebarsjs.com/guide/expressions.html#html-escaping). This means if you use a special characters such as & <, etc. they will be transformed into \&amp; \&lt; etc.\
To prevent HTML-escaping, use will need to use triple stashes. For example: {{{connector.header}}}.\
For the same reason, be careful when constructing paths which use \ as this character is used to escape other characters.

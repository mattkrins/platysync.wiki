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
* **escape**: {{escape '& <'}} > **\&amp; \&lt**

### Note
Handlebar template [HTML-escaping](https://handlebarsjs.com/guide/expressions.html#html-escaping) has been **disabled** by default. If you wish to escape HTML to transform special characters such as & <, etc. into \&amp; \&lt; etc, then you will need to use the [escape](https://github.com/mattkrins/cdapp/wiki/Templates/_edit#custom-helpers) custom helper.
## About
Templates are used to build dynamic paths, names, strings, etc. based on the current [connector](https://github.com/mattkrins/cdapp/wiki/Connectors) being consumed.\
CDAPP uses the [Handlebars](https://handlebarsjs.com/guide/) templating language, and as such any helpers and logic which is provided by Handlebars will be available in CDAPP templates.

### Note
Handlebar template [HTML-escaping](https://handlebarsjs.com/guide/expressions.html#html-escaping) has been **disabled** by default. If you wish to escape HTML to transform special characters such as & <, etc. into \&amp; \&lt; etc, then you will need to use the [$escape](https://github.com/mattkrins/cdapp/wiki/Templates/_edit#custom-helpers) custom helper.\
_* Schemas prior to 0.5 do not use the $ in front._

### Custom Helpers
CDAPP provides a number of pre-built custom helpers which can be used. Examples provided.
* **$upper**: _Converts the input to uppercase._\
{{$upper 'HELLO world'}} > **HELLO WORLD**
* **$lower**: _Converts the input to lowercase._\
{{$lower 'HELLO world'}} > **hello world**
* **$title**: _Converts the input to title case (first letter of each word capitalized)._\
{{$title 'HELLO world'}} > **Hello World**
* **$cap**: _Capitalizes the first letter of the input._\
{{$cap 'hello world'}} > **Hello world**
* **$clean**: _ Removes extra whitespaces and newline characters from the input._\
{{$clean 'hello \n world \n'}} > **hello world**
* **$inc**: _Increments a numeric value by 1._\
{{$inc '2'}} > **3**
* **$grad**: _Converts a numeric value to a graduation year._\
{{$grad '7'}} > **2029** _(if run in 2024)_
* **$find**: _Searches for the substring. Returns true if found, false otherwise._\
{{$find 'haystack' 'needle'}} > **false**
* **$rand**: _Generates a random integer between the specified range (inclusive)._\
{{$rand 1 9}} > **5**
* **$special**: _Generates a random special character from the set '!?$%&*)>'._\
{{$special}} > **%**
* **$word**: _Retrieves a random word from the [dictionary](https://github.com/mattkrins/cdapp/blob/main/modules/dictionary.js)._\
{{$word}} > **bread**
* **$escape**: _Escapes special characters in the input string._\
{{$escape '& <'}} > **\&amp; \&lt**
* **$dir**: _Prints working directory of cdapp._\
{{$dir}} > **C:\Users\user\AppData\Roaming\cdapp**

### Examples
* Generate a user password\
**Template**: {{$word}}{{$rand 1 9}}{{$cap ($word)}}{{$special}}\
**Outputs**: hello5What$, this2Cat&, blue9Tame#
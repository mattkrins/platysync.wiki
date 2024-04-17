## About
Templates are used to build dynamic paths, names, strings, etc. based on the current [connector](https://github.com/mattkrins/platysync/wiki/Connectors) being consumed.\
PlatySync uses the [Handlebars](https://handlebarsjs.com/guide/) templating language, and as such any helpers and logic which is provided by Handlebars will be available in PlatySync templates.\
Most fields, such as in the conditions builder & various actions you will see the following icon:
![image](https://github.com/mattkrins/platysync/assets/2367602/225ce252-85ed-491b-ab0e-0d21f1489e68)\
This icon denotes the field can use the templating language. Clicking on the icon will open the [Template Explorer](https://github.com/mattkrins/platysync/wiki/Templates#template-explorer).

### Notes
* Handlebar template [HTML-escaping](https://handlebarsjs.com/guide/expressions.html#html-escaping) has been **disabled** by default. If you wish to escape HTML to transform special characters such as & <, etc. into \&amp; \&lt; etc, then you will need to use the [$escape](https://github.com/mattkrins/platysync/wiki/Templates#custom-helpers) custom helper.

### Custom Helpers
PlatySync provides a number of pre-built custom helpers which can be used. Examples provided.
* **$upper**: _Converts the input to uppercase._\
`{{$upper 'HELLO world'}}` > **HELLO WORLD**
* **$lower**: _Converts the input to lowercase._\
`{{$lower 'HELLO world'}}` > **hello world**
* **$title**: _Converts the input to title case (first letter of each word capitalized)._\
`{{$title 'HELLO world'}}` > **Hello World**
* **$cap**: _Capitalizes the first letter of the input._\
`{{$cap 'hello world'}}` > **Hello world**
* **$clean**: _ Removes extra whitespaces and newline characters from the input._\
`{{$clean 'hello \n world \n'}}` > **hello world**
* **$inc**: _Increments a numeric value by 1._\
`{{$inc '2'}}` > **3**
* **$grad**: _Converts a numeric value to a graduation year._\
`{{$grad '7'}}` > **2029** _(if run in 2024)_
* **$find**: _Searches for the substring. Returns true if found, false otherwise._\
`{{$find 'haystack' 'needle'}}` > **false**
* **$rand**: _Generates a random integer between the specified range (inclusive)._\
`{{$rand 1 9}}` > **5**
* **$special**: _Generates a random special character from the set '!?$%&*)>'._\
`{{$special}}` > **%**
* **$word**: _Retrieves a random word from the [dictionary](https://github.com/mattkrins/platysync/blob/main/modules/dictionary.js)._\
`{{$word}}` > **bread**
* **$escape**: _Escapes special characters in the input string._\
`{{$escape '& <'}}` > **\&amp; \&lt**
* **$dir**: _Prints working directory of platysync._\
`{{$dir}}` > **C:\Users\user\AppData\Roaming\platysync**

### Examples
* Generate a user password\
**Template**: {{$word}}{{$rand 1 9}}{{$cap ($word)}}{{$special}}\
**Outputs**: hello5What$, this2Cat&, blue9Tame#

### PDF Templates
Similar to PlatySync templates, when using the Write PDF action, PDFs can be generated and filled using templates.\
PDF templates utilize the Adobe [Form](https://helpx.adobe.com/au/sign/using/create-forms-with-acrobat.html) system.\
To dynamically enter data from your entry/connector, create a new form field and set the name to the template needed.\
![image](https://github.com/mattkrins/platysync/assets/2367602/a772e82a-5d63-44a8-b672-2ab8453d6a02)
![image](https://github.com/mattkrins/platysync/assets/2367602/c32958b2-1e3e-439c-9723-573fcca3e1b6)

### Template Explorer
The Template Explorer helps build template strings showing data available to use from [connectors](https://github.com/mattkrins/platysync/wiki/Connectors), [files](https://github.com/mattkrins/platysync/wiki/Templates#files), [actions](https://github.com/mattkrins/platysync/wiki/Rules#actions) and [helpers](https://github.com/mattkrins/platysync/wiki/Templates#custom-helpers).\
![image](https://github.com/mattkrins/platysync/assets/2367602/28fd275a-e889-4bf9-b95d-3456f32c317d)\
Only connectors which have been added to the rule will be shown. If you do not see a connector, you may need to [add it](https://github.com/mattkrins/platysync/wiki/Rules#settings).\
Selecting a connector will show the headers/columns available for use. Select one insert into the field:\
![image](https://github.com/mattkrins/platysync/assets/2367602/dc98b357-9315-409c-82d5-3d0f24a41330) 
![image](https://github.com/mattkrins/platysync/assets/2367602/fa3f2969-e30e-468c-805c-3fd7e1a8a6d8)\
Select Files to add an uploaded file. This template will be replaced with the OS directory path to the file.\
![image](https://github.com/mattkrins/platysync/assets/2367602/2ade9c30-2982-4821-b25a-488d7eb75b7c)\
To create more advanced templates, or format text, you may want to use a [helper](https://github.com/mattkrins/platysync/wiki/Templates#custom-helpers).\
![image](https://github.com/mattkrins/platysync/assets/2367602/8a09d70d-36ad-4d51-9e51-6ff622f59aae)

### Files
The file manager can be used to add static data into PlatySync.

![image](https://github.com/mattkrins/platysync/assets/2367602/89bce9ba-aab8-464f-ac3d-72fb78284c93)

For example, you may want to upload a [templated PDF](https://github.com/mattkrins/platysync/wiki/Templates#pdf-templates) to the file manager.\
Once a file is updated, you can access it within handlebar templates like such: `{{$file.fileName}}`

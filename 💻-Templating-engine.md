# What are templating engines?
In short a templating engine allows you to dynamically add content from for example a database to your web pages. In my project I will use it to display the user login information as well as the updated information when the user decides to edit their name. To use a view engine you need to install it as a `npm` package and use `app.set('view engine', 'your template engine')` to set your view engine to the templating you just installed. For the templating engine our lecturers recommended to either use handlebars or EJS, So I decided to compare the two in a harrison profile. A harrison profile allows you to quickly conclude which of two or more options are better based on specific demands; `++` is the best score whereas `--` is the lowest. I phrased the second demand wrongly, the way it's phrased currently it can be interpreted as EJS being more difficult than handlebars; which is not the case. 

# EJS
EJS is an embedded JavaScript template engine. EJS lets you generate HTML markup with plain JavaScript. It uses `<%` as it's scriplet tags, the tags relevant for me are `<%=` and `<%-` which allows me to put the output of a value. for example `<li><%= name %></li>` will display the name of the user that is logged in. `<%-` is useful when using partials as it allows you to  output the unescaped value.

# Handlebars
Handlebars is a simple templating language that is also compatible with another template called Mustache. It uses a template and an input object to generate HTML or other text formats. Handlebars uses `{{ }}` for their expressions. To use the same example as with EJS this is what the code looks like when you want to display the name of a user`<li><{{ name }}</li>`

## EJS vs Handlebars
![Harrison profile](https://github.com/Aidan98/Project-Tech-2022/blob/main/public/images/harrison_profile.png?raw=true)
# My choice
The results from the Harrison profile is clear EJS scores better than Handlebars, so I will be using EJS as my templating engine. The reason I gave Handlebars a average score on difficulty is because although it looks simple to use I have zero experience in using it in addition a lot of my fellow students were having issues using Handlebars which makes it average.
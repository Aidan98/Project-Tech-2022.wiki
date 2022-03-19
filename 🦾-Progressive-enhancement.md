# What is progressive enhancement
What is progressive enhancement? Progressive enhancement (PE) is design philosophy that aims to provide the most important content and functionality to as many users as possible, while also delivering an enhanced experience to those users that have more modern browsers that can run all the required code.

# First example
My feature allows new users to select their favourite genres of music by clicking the checkboxes of the genre(s) of music they like. The **Problem** is that the checkboxes are rather small and on mobile they are almost impossible to select. So my goal is to enhance this experience by using CSS and JavaScript to change it looks and behaviour without compromising the base functionality of the checkboxes.
***
![Register page html only](https://github.com/Aidan98/Project-Tech-2022/blob/main/public/images/checkboxes_html.png?raw=true)
_Register page with only HTML enabled_
The html looks like this: 

```
                    <fieldset>
                    <legend>Music interests</legend>
                    <ul class="genre_picker">
                    <li class="selection"><input type="checkbox" id="genre" name="genre" value="Electronic">
                        <p><span>Electronic</span></p>
                        <label for="genre"> Electronic</label>
                    </li>
                    <li class="selection"><input type="checkbox" id="genre" name="genre" value="Blues">
                        <p><span>Blues</span></p>
                        <label for="genre">Blues</label>
                    </li>
                    <li class="selection"> <input type="checkbox" id="genre" name="genre" value="Pop">
                        <p><span>Pop</span></p>
                        <label for="genre">Pop</label>
                    </li>
                    <li class="selection"> <input type="checkbox" id="genre" name="genre" value="Country">
                        <p><span>Country</span></p>
                        <label for="genre">Country</label>
                    </li>
                    <li class="selection"> <input type="checkbox" id="genre" name="genre" value="House">
                        <p><span>House</span></p>
                        <label for="genre">House</label>
                    </li>
                    <li class="selection"> <input type="checkbox" id="genre" name="genre" value="Hip Hop">
                        <p><span>Hip hop</span></p>
                        <label for="genre">Hip hop</label>
                    </li>
                    <li class="selection"> <input type="checkbox" id="genre" name="genre" value="Jazz">
                        <p><span>Jazz</span></p>
                        <label for="genre">Jazz</label>
                    </li>
                    <li class="selection">
                        <input type="checkbox" id="genre" name="genre" value="RB">
                        <p><span>R & B</span></p>
                        <label for="genre">R & B</label>
                    </li>
                    <li class="selection"> <input type="checkbox" id="genre" name="genre" value="Hard rock">
                        <p><span>Hard rock</span></p>
                        <label for="genre">Hard rock</label>
                    </li>
                    <li class="selection">
                        <input type="checkbox" id="genre" name="genre" value="Kpop">
                        <p><span>Kpop</span></p>
                        <label for="genre">Kpop</label>
                    </li>
                    <li class="selection">
                        <input type="checkbox" id="genre" name="genre" value="Metal">
                        <p><span>Metal</span></p>
                        <label for="genre">Metal</label>
                    </li>
                </ul>
                <a href="http://" target="_blank" rel="noopener noreferrer" id="moreLess">More genres</a>
                </fieldset>
```
## Add CSS
So now that you know how the `HTML`looks like, let's add `CSS`. I want my checkboxes to resemble buttons and add an extra column to the list to make better use of space on desktop. So let's start with selecting all the `list-items` individually and assign it a `grid-area`. Grid-area helps tie a specific element to a specific spot within the grid you have setup. The code:

```
ul>li:nth-of-type(1){
        grid-area: item1;
    }
    ul>li:nth-of-type(2){
        grid-area: item2;
    }
    ul>li:nth-of-type(3){
        grid-area: item3;
    }
    ul>li:nth-of-type(4){
        grid-area: item4;
    }
    ul>li:nth-of-type(5){
        grid-area: item5;
    }
    ul>li:nth-of-type(6){
        grid-area: item6;
    }
    ul>li:nth-of-type(7){
        grid-area: item7;
    }
    ul>div>li:nth-of-type(8){
        grid-area: item8;
    }
    ul>div>li:nth-of-type(9){
        grid-area: item9;
    }
    ul>div>li:nth-of-type(10){
        grid-area: item10;
    }
    ul>div>li:nth-of-type(11){
        grid-area: item11;
    }
```
Now let's create the grid, we do this by adding `display: grid;` to the parent element. Next we setup the amount of columns we want and how big we want these columns to be by using `grid-template-columns: 140px 140px;` and setting `grid-template-rows` to auto. Now we assign each `list-item` to a specific column within the grid, we do this by using `grid-template-areas`. Your code should look something like this:

```
.genre_picker { 
        display: grid;
        grid-template-columns: 140px 140px;
        grid-template-rows: auto;
        grid-template-areas: 
        "item1 item2"
        "item3 item4"
        "item5 item6"
        "item7 item8"
        "item9 item10"
        "item11 . ";
        column-gap: 10px;
        text-align: unset;
        margin: 0; 
        padding: 0;  
        list-style: none; 
      }  
```
Next we add some styling and make the checkboxes look more like buttons and some animation.

```
.selection {
        position: relative;
        width: 140px;
        height: 100px;
        margin: 5px;
        border: 2px solid #3EC4F3;
        box-sizing: border-box;
      }
    
      .selection p {
        width: 100%;
        height: 100%;
        display: flex;
        justify-content: center;
        align-items: center;
        line-height: 25px;
        transition: .5s ease;
        top: -16;
        left: 0;
        position: absolute;
        z-index: -1;
      }
      
      .selection input {
        position: absolute;
        top: 0;
        left: 0;
        width: 140px;
        height: 100px;
        opacity: 0;
        cursor: pointer;
      }
@keyframes slidein {
    from {
      margin-top: 100%;
      width: 300%;
    }
  
    to {
      margin: 0%;
      width: 100%;
    }
  }
```
## Result
![Checkboxes with css](https://github.com/Aidan98/Project-Tech-2022/blob/main/public/images/checkboxes_css.png?raw=true)
Now that we have added the CSS the checkboxes look more like buttons and are easier to read and click. However this has made the page rather long and forces the user to scroll down to click the register button. Not to worry we can fix this by adding `JavaScript`. But first we put a `div` around the checkboxes we want to hide, I have chosen to hide the last 5 of the 11 checkboxes so that slightly more than half is immediately visible to the user. Next we add `<a href="http://" target="_blank" rel="noopener noreferrer" id="moreLess">More genres</a>` to function as our button to hide and show more checkboxes **Code:** 

```
<ul class="genre_picker">
                    <li class="selection"><input type="checkbox" id="genre" name="genre" value="Electronic">
                        <p><span>Electronic</span></p>
                        <label for="genre"> Electronic</label>
                    </li>
                    <li class="selection"><input type="checkbox" id="genre" name="genre" value="Blues">
                        <p><span>Blues</span></p>
                        <label for="genre">Blues</label>
                    </li>
                    <li class="selection"> <input type="checkbox" id="genre" name="genre" value="Pop">
                        <p><span>Pop</span></p>
                        <label for="genre">Pop</label>
                    </li>
                    <li class="selection"> <input type="checkbox" id="genre" name="genre" value="Country">
                        <p><span>Country</span></p>
                        <label for="genre">Country</label>
                    </li>
                    <li class="selection"> <input type="checkbox" id="genre" name="genre" value="House">
                        <p><span>House</span></p>
                        <label for="genre">House</label>
                    </li>
                    <li class="selection"> <input type="checkbox" id="genre" name="genre" value="Hip Hop">
                        <p><span>Hip hop</span></p>
                        <label for="genre">Hip hop</label>
                    </li>
                    <div id="container">
                    <li class="selection"> <input type="checkbox" id="genre" name="genre" value="Jazz">
                        <p><span>Jazz</span></p>
                        <label for="genre">Jazz</label>
                    </li>
                    <li class="selection">
                        <input type="checkbox" id="genre" name="genre" value="RB">
                        <p><span>R & B</span></p>
                        <label for="genre">R & B</label>
                    </li>
                    <li class="selection"> <input type="checkbox" id="genre" name="genre" value="Hard rock">
                        <p><span>Hard rock</span></p>
                        <label for="genre">Hard rock</label>
                    </li>
                    <li class="selection">
                        <input type="checkbox" id="genre" name="genre" value="Kpop">
                        <p><span>Kpop</span></p>
                        <label for="genre">Kpop</label>
                    </li>
                    <li class="selection">
                        <input type="checkbox" id="genre" name="genre" value="Metal">
                        <p><span>Metal</span></p>
                        <label for="genre">Metal</label>
                    </li>
                </div>
                </ul>
```
Now in order to maintain the structure of the grid we will have to split in two, the one that is visible and the one that is hidden.

```
.genre_picker { 
        display: grid;
        grid-template-columns: 140px 140px;
        grid-template-rows: auto;
        grid-template-areas: 
        "item1 item2"
        "item3 item4"
        "item5 item6"
        "item12 item12" ;
        column-gap: 10px;
        text-align: unset;
        margin: 0; 
        padding: 0;  
        list-style: none; 
      }  
      li {
        font-size: unset;
    }
    
    #container {
        display: grid;
        grid-area: item12;
        grid-template-columns: 140px 140px;
        grid-template-rows: auto;
        grid-template-areas:         
        "item7 item8"
        "item9 item10"
        "item11 .";
        column-gap: 10px;
        text-align: unset;
        margin: 0; 
        padding: 0;  
        list-style: none; 
    }
```
### Add JavaScript
Now we can finally add JavaScript. We start by selecting all the necessary elements from our html
```
let labels = document.querySelectorAll('form fieldset ul li label')
let hideItems = document.getElementById('container')
const btn = document.getElementById('moreLess')
```
The `a` tag display is by default set to `none` because if the users browser does not support JavaScript there is no reason to display it and will only cause confusion. Thus we have to enable it in our JavaScript: `btn.style.display= 'block'`. Next we want to display the hidden data when the button is clicked and hide when it is clicked again. We start by creating a boolean that tells if the checkboxes are hidden or not, by default it is set to true. Next we create a function that checks if the checkboxes are hidden, if so it will display the hidden content and change the `a` text to "Less genres", if not the opposite is true. **Code:**

```
let isHidden = true;

function moreGenres() {
    if (isHidden === true) {
        hideItems.style.display= 'grid'
        btn.textContent = 'Less genres'
        isHidden = false
    } else {
        hideItems.style.display = 'none'
        btn.textContent = 'more genres'
        isHidden = true

    }

}

btn.addEventListener('click', moreGenres)
```

### Final result
And viola! we are done. We now have checkboxes that are easier accessible and better looking for users whose browsers support it while maintaining the functionaly when these features are not available.
![checkoxes with js](https://github.com/Aidan98/Project-Tech-2022/blob/main/public/images/checkboxes_js.png?raw=true)

# Second example
I want to display error messages to the user when fields are left empty or are otherwise filled incorrectly.
we start by creating an `array` where the errors will be stored `let errors = [];`

```
 const { name, email, password, password2, genre} = req.body
    let errors = [];

    //CHECK FIELDS
    if (!name || !email || !password || !password2 ) {
        errors.push({msg: 'Please fill in all fields'})   
    }

    //CHECK PASSWORDS
    if (password != password2) {
        errors.push({ msg: 'Please make sure your passwords match'})
    }

    //CHECK PASSWORD LENGTH
    if (password.length < 8) {
        errors.push({msg: 'Your password needs to be at least 8 characters long'})
    }
    //RENDER PAGE WITH DATA
    if (errors.length > 0 ) {
        res.render('./register', {
            errors,
            name,
            email,
            password,
            password2,
            genre
        })
    }
```

## EJS
```
<% if(typeof errors != 'undefined') {%> 
    <% errors.forEach((error) =>{  %>
        <div class="error_messages">
            <input type="checkbox" id="<%= error.msg%>">
            <label class="close" for="<%= error.msg %>">
                <i class="icon-remove"></i>
            </label>
            <p><%=  error.msg %></p>
        </div>
        <% }) %> 
<%  }%> 
```

### Display error messages
```
<fieldset>
                    <legend>Register</legend>
                    <%- include ('./partials/errorMessages')-%>                   
                    <input type='name' id='name' name='name' class='form-control' placeholder='Enter Name'                        
                        value='<%= typeof name != 'undefined' ? name : '' %>' /> 
                    <input type='email' id='email' name='email' class='form-control' placeholder='Enter Email'
                        value='<%= typeof email != 'undefined' ? email : '' %>' />
                    <input type='password' id='password' name='password' class='form-control'
                        placeholder='Create Password' value='<%= typeof password != 'undefined' ? password : '' %>' />
                    <input type='password' id='password2' name='password2' class='form-control'
                        placeholder='Confirm Password' value='<%= typeof password2 != 'undefined' ? password2 : '' %>' />
                </fieldset>
```
## Result
![Result html only](https://github.com/Aidan98/Project-Tech-2022/blob/main/public/images/register_html.png?raw=true)

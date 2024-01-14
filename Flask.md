## What is Flask?

Flask is designed to make it easy to build web applications quickly and with minimal code. Flask is a micro web framework written in Python. It is classified as a microframework because it does not require particular tools or libraries, yet it provides components for developing web applications. Flask is simple, easy to learn, and doesn't impose any dependencies on you.


## What's Covered in this Tutorial?

In this tutorial, we will walk through the basics of Flask, covering topics such as:

- [Setting up a Flask environment](#setting-up-flask-environment)
- [Templates for routes (pages)](#templates)
- [User inputs and forms](#Handling-User-Inputs-with-Flask-GET-and-POST-Methods)

This tutorial was based on [this YouTube playlist](https://www.youtube.com/watch?v=QnDWIZuWYW0&list=PL-osiE80TeTs4UjLw5MM6OjgkjFeUxCYH&index=2&ab_channel=CoreySchafer) and created with the help of ChatGPT

## Setting up Flask environment
Certainly! Below is an example section for setting up a Flask environment in your tutorial:

---

# Setting Up Your Flask Environment

Before you start building web applications with Flask, you need to set up your development environment. Follow these steps to get everything in place:

## Step 1: Install Flask

Open your terminal or command prompt and use the following command to install Flask using pip, the Python package installer *Note:* as usual it is recommended to use a virtual environment :

```bash
pip install Flask
```

This command will download and install Flask and its dependencies.

## Step 2: Create a Simple Flask App

Now, let's create a simple Flask application to make sure everything is set up correctly. Create a new file, for example, `app.py`, and add the following code:

```python
from flask import Flask

# Instatiating Flask and passing the module (for more on __name__ check the python tutorial)
app = Flask(__name__)


@app.route('/')
def hello_world():
    return 'Hello, Flask World!'

if __name__ == '__main__':
    # With debug = True we are setting the programme to rerun every time we save the python script
    app.run(debug=True)
```

This code sets up a basic Flask app with a single route ('/') that returns a "Hello, Flask World!" message. Save the file.

## Step 3: Run Your Flask App

In the terminal or command prompt, navigate to the directory where you saved `app.py` and run the following command:

```bash
python app.py
```

You should see output indicating that the Flask development server is running. Open your web browser and go to [http://localhost:5000](http://localhost:5000). You should see your "Hello, Flask World!" message.

<details>
<summary> Explaination of the code </summary>
In Flask, the `@app.route` decorator is used to associate a URL route with a specific function. This decorator tells Flask that when a particular URL is accessed, it should execute the decorated function and return the result as the response to that URL.

Here's a breakdown of the `@app.route` decorator:

1. **`@app`**: This is a reference to the Flask application instance. When you create a Flask application, you typically create an instance of the `Flask` class and assign it to a variable named `app`. This variable is then used to define routes, handle requests, and more.

2. **`.route`**: This is a method of the Flask application object (`app`). It is used to define a route for the web application.

When you use `@app.route('/some_path')` as a decorator above a function definition, you are telling Flask that the function below is associated with the specified URL path (`'/some_path'` in this case).

Here's a simple example:

```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def home():
    return 'Welcome to the home page!'

@app.route('/about')
def about():
    return 'This is the about page.'
```

In this example:

- When a user accesses the root URL (`'/'`), the `home` function is executed, and the message "Welcome to the home page!" is returned.

- When a user accesses the URL `'/about'`, the `about` function is executed, and the message "This is the about page." is returned.

Decorators in Python, in general, are a way to modify or extend the behavior of functions or methods. They are applied using the `@decorator` syntax. In the case of Flask, the `@app.route` decorator helps Flask map specific URLs to the corresponding functions, making it easy to define the behavior of your web application for different routes. They are *kinda* like C++ template (not really but gives you an idea)
</details>

# Templates
Flask provides a powerful templating engine called Jinja2, which allows you to embed dynamic content in your HTML files. 

## Step 1: Create Flask Application

Create a file named `app.py` and set up a basic Flask application:

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route('/')
def index():
    return render_template('index.html')

if __name__ == '__main__':
    app.run(debug=True)
```

## Step 2: Create Templates Folder

Inside your project directory, create a folder named `templates`. Flask looks for templates in this folder by default.

## Step 3: Create HTML Template

In the `templates` folder, create a file named `index.html`. Add some basic HTML content:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Flask Templates Tutorial</title>
</head>
<body>
    <h1>Hello from Flask!</h1>
    <p>This is a simple HTML template.</p>
</body>
</html>
```

## Step 4: Run Your Flask App

In the terminal, run your Flask application:

```bash
python app.py
```

Visit [http://localhost:5000](http://localhost:5000) in your browser, and you should see your HTML template rendered.

## Step 5: Dynamic Content with Jinja2

Jinja2 allows you to inject dynamic content into your HTML templates. Update your `app.py` and `index.html` as follows:

### app.py

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route('/')
def index():
    name = "Flask User"
    return render_template('index.html', name=name)

if __name__ == '__main__':
    app.run(debug=True)
```

### index.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Flask Templates Tutorial</title>
</head>
<body>
    <h1>Hello, {{ name }}!</h1>
    <p>This is a simple HTML template with dynamic content.</p>
</body>
</html>
```

Now, your template includes a dynamic variable `name` that is passed from the Flask route.

That's it! You've successfully created and used HTML templates in Flask. This is just the beginning – Flask and Jinja2 provide powerful features for building dynamic and interactive web applications.



# Handling User Inputs with Flask: GET and POST Methods

In this tutorial, we'll explore how to handle user inputs using Flask. We'll create a simple web page with a slider, a button, and a text input. We'll use both GET and POST methods to obtain and process user inputs.

## Step 1: Create Flask Application

Create a file named `app.py` and set up a basic Flask application:

```python
from flask import Flask, render_template, request

app = Flask(__name__)

@app.route('/', methods=['GET', 'POST'])
def index():
    if request.method == 'POST':
        # Handle form submissions
        slider_value = int(request.form.get('slider'))
        button_clicked = request.form.get('button')
        text_input = request.form.get('text_input')
        # Process the data as needed

    else:
        # Render the initial page
        slider_value = 50  # Default slider value
        button_clicked = None
        text_input = ''

    return render_template('index.html', slider_value=slider_value, button_clicked=button_clicked, text_input=text_input)

if __name__ == '__main__':
    app.run(debug=True)
```

## Step 2: Create Templates Folder

Inside your project directory, create a folder named `templates`.

## Step 3: Create HTML Template

In the `templates` folder, create a file named `index.html`. Add HTML code for the form, slider, button, and text input:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Flask User Inputs Tutorial</title>
</head>
<body>
    <h1>Control the Elements</h1>
    
    <form method="post" action="/">
        <label for="slider">Slider:</label>
        <input type="range" id="slider" name="slider" min="0" max="100" value="{{ slider_value }}">
        <br>

        <label for="button">Button:</label>
        <button type="submit" name="button" value="clicked">Click me!</button>
        <br>

        <label for="text_input">Text Input:</label>
        <input type="text" id="text_input" name="text_input" value="{{ text_input }}">
        <br>

        <input type="submit" value="Submit">
    </form>
    
    {% if button_clicked %}
        <p>Button clicked!</p>
    {% endif %}
</body>
</html>
```

## Step 4: Run Your Flask App

In the terminal, run your Flask application:

```bash
python app.py
```

Visit [http://localhost:5000](http://localhost:5000) in your browser. You can now control the slider, click the button, and enter text. The page will display the current values and inform you if the button was clicked.

That's it! You've successfully handled user inputs with Flask using both GET and POST methods.

## A little extra

*Side note:* In this tutorial Server = Flask | Client = (HTML) Webpage

In Flask, you can use JavaScript to handle the change event of the slider on the client side and then trigger an action on the server side when the slider value is changed. Here's a simple example of how you can achieve this:

### Step 1: Modify your HTML template (`templates/index.html`)

Add a JavaScript function to send an AJAX request when the slider value changes:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Flask User Inputs Tutorial</title>
</head>
<body>
    <h1>Control the Elements</h1>
    
    <form method="post" action="/">
        <label for="slider">Slider:</label>
        <input type="range" id="slider" name="slider" min="0" max="100" value="{{ slider_value }}" oninput="handleSliderChange(this.value)">
        <br>

        <label for="button">Button:</label>
        <button type="submit" name="button" value="clicked">Click me!</button>
        <br>

        <label for="text_input">Text Input:</label>
        <input type="text" id="text_input" name="text_input" value="{{ text_input }}">
        <br>

        <input type="submit" value="Submit">
    </form>
    
    {% if button_clicked %}
        <p>Button clicked!</p>
    {% endif %}

    <script>
        function handleSliderChange(value) {
            // Send an AJAX request to the server
            var xhr = new XMLHttpRequest();
            xhr.open("POST", "/", true);
            xhr.setRequestHeader("Content-Type", "application/x-www-form-urlencoded");
            xhr.send("slider=" + value);

            // You can also handle the response from the server if needed
            xhr.onreadystatechange = function() {
                if (xhr.readyState == 4 && xhr.status == 200) {
                    console.log("Slider value updated on the server");
                }
            };
        }
    </script>
</body>
</html>
```

### Step 2: Modify your Flask app (`app.py`)

Update your Flask route to handle the AJAX request and trigger the desired behavior when the slider value changes:

```python
from flask import Flask, render_template, request, jsonify

app = Flask(__name__)

@app.route('/', methods=['GET', 'POST'])
def index():
    if request.method == 'POST':
        slider_value = int(request.form.get('slider'))
        button_clicked = request.form.get('button')
        text_input = request.form.get('text_input')

        # Process the data as needed
        # Trigger behavior when the slider value changes
        print(f"Slider value changed: {slider_value}")

        # You can return a JSON response if needed
        return jsonify(success=True)

    else:
        # Render the initial page
        slider_value = 50  # Default slider value
        button_clicked = None
        text_input = ''

    return render_template('index.html', slider_value=slider_value, button_clicked=button_clicked, text_input=text_input)

if __name__ == '__main__':
    app.run(debug=True)
```

In this example, the `handleSliderChange` JavaScript function is triggered whenever the slider value changes. It sends a POST request to the server with the new slider value. The Flask route `/` handles this request, and you can add the desired behavior inside the route block when the slider value changes.

Please note that this is a basic example, and you might need to adapt it based on your specific requirements.

### Why do I have to use JavaScript and not Jinja2?
Jinja2 is a templating engine that operates on the server side, meaning it helps generate dynamic content on the server before it is sent to the client. It doesn't have direct control over client-side events, such as changes to a slider on the user's browser.

However, you can use Jinja2 to dynamically generate HTML and JavaScript code that can work with the slider on the client side. For example, you might use Jinja2 to set the initial value of the slider based on a variable from the server, and then use JavaScript to handle events like slider changes.

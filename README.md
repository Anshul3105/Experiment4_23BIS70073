# 📝 Live Character Counter for Text Area

## 🎯 Objective

Create a simple feature that displays a **live character count** as the user types in a `<textarea>`. This task helps you practice **real-time event handling** and **dynamic content updates** to improve user interaction and feedback.


## 📋 Task Description

Build a web page that includes:

- A **textarea** where the user can input text.
- A **live character counter** displayed below or beside the textarea.

### ✅ Functionality Requirements

- The counter should:
  - Update **immediately** as the user types or deletes content.
  - Show the **current number of characters** entered.
  - Provide **clear and instant feedback**.

> This task focuses on DOM manipulation using JavaScript and reinforces user-centric UI behavior.
## 🧑‍💻 Codes
### HTML5 [View Code](main.html)
```html
<!DOCTYPE html>
<html lang = "en">
    <head>
        <meta charset="UTF-8">
        <meta name ="viewport" content="width=device-width, initial-scale =1.0">
        <title>live Character Counter. </title>
    </head>
    <body>
        <h2> Live Character Counter.</h2>
        <textarea id ="textinput" placeholder="Start typing ......"></textarea>
        <div class = "Counter">
            Character Counting : <span id ="charCount">0</span>
        </div>
        <script>
            const textarea=document.getElementById('textinput');
            const counter=document.getElementById('charCount');
            textarea.addEventListener('input', ()=>{
                counter.textContent = textarea.value.length;
            });
        </script>
    </body>
</html>

```
## 📸 Screenshot - Output
![Alt Text](Result1.png)
![Alt Text](Result2.png)

## Learning Outcome
- Gain experience with real-time **DOM event handling**.
- Practice **updating UI dynamically** with JavaScript.
- Improve **user interaction feedback** using simple logic.

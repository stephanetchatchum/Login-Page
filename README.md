# Login Page

A simple, responsive login page built with HTML and CSS. This project provides a clean and modern interface for user authentication, featuring form validation placeholders and social login options.

## Features

- **Responsive Design**: Adapts to different screen sizes.
- **Modern UI**: Uses a purple color scheme with smooth hover effects.
- **Form Elements**: Email/Username and Password fields with a submit button.
- **Forgot Password Link**: Quick access to password recovery.
- **Social Login Icons**: Options to login with other accounts (e.g., Google, Facebook, etc.).
- **Sign Up Link**: Encourages new user registration.

## Technologies Used

- **HTML5**: Structure of the webpage.
- **CSS3**: Styling and layout, including custom properties for colors and shadows.

## Installation

1. Clone or download this repository to your local machine.
2. Navigate to the project directory.
3. Open `index.html` in your web browser.

No additional dependencies or server setup required, as this is a static webpage.

## Usage

1. Open `index.html` in a web browser.
2. Enter your email or username in the first field.
3. Enter your password in the second field.
4. Click the "Log In" button to submit the form.
5. Use the "Forgot Password" link if needed.
6. Alternatively, click on the social login icons in the footer to log in with another account.
7. If you're not a member, click the "Sign up for free" link.

### Code Structure

The project consists of the following files:

- `index.html`: The main HTML file containing the structure of the login page.
- `style.css`: The CSS file for styling the page.
- `images/`: A folder containing images for social login icons (e.g., 1.png, 2.png, etc.).

### Example HTML Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Login Page</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>Login to this Website</h1>
        </div>
    </div>
    <form action="">
        <label for="">Email or Username</label>
        <input type="text" name="" id="">
        <label for="">Password</label>
        <input type="Password" name="" id="">
        <a href="#">Forgot Password</a>
        <input type="submit" value="Log In">
    </form>
    <div class="footer">
        <h3>Login with another account</h3>
        <div class="images">
            <img src="images/1.png" alt="">
            <!-- More images -->
        </div>
        <a href="#">Not a member yet? <strong>Sign up for free</strong></a>
    </div>
</body>
</html>
```

### Example CSS Styling

```css
:root {
    --main-color: #6400e4;
    --box-shadow: 0px 3px 5px 0px rgba(0,0,0,0.34);
    /* More variables */
}

body {
    font-family: "Nunito", sans-serif;
}

form {
    display: flex;
    flex-direction: column;
    margin: 30px 0;
}

/* More styles for inputs, buttons, etc. */
```

## Contributing

Feel free to fork this repository and submit pull requests for improvements or bug fixes.

## License

This project is open-source and available under the [MIT License](https://opensource.org/licenses/MIT).
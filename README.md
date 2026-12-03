# Ex02 Commercial Website
## Date:03.12.2026

## AIM
To create a commercial website using CSS Flexbox.

## ALGORITHM
### STEP 1
Create an HTML file (index.html)

### STEP 2
Create a CSS file (style.css)

### STEP 3
Include a navigation bar with links to different sections.

### STEP 4
Add structured sections for Homepage, Products / Services, About Us, Contact Details and User Account.

### STEP 5
Include social media links at the footer with copyright information.

### STEP 6
Define global styles for fonts, colors, and layout.

### STEP 7
Style the header, navigation bar, and sections.

### STEP 8
Use Flexbox for layout design.

### STEP 9
Add hover effects and transitions for interactivity.

### STEP 10
Add Images and Media.

### STEP 11
Use optimized images for a professional look.

### STEP 12
Open the HTML file in a browser to check layout and functionality.

### STEP 13
Fix styling issues and refine content placement.

### STEP 14
Deploy the website.

### STEP 15
Upload to GitHub Pages for free hosting.

## PROGRAM
```
index.html


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>StyleHub - Online Shopping</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <!-- Header -->
    <header>
        <h1>StyleHub</h1>
        <nav>
            <a href="#home">Home</a>
            <a href="#products">Products</a>
            <a href="#about">About Us</a>
            <a href="#contact">Contact</a>
            <a href="#account">Account</a>
        </nav>
    </header>

    <!-- Home -->
    <section id="home" class="hero">
        <div>
            <h2>Welcome to StyleHub</h2>
            <p>Discover the latest fashion at amazing prices.</p>
            <a href="#products" class="btn">Shop Now</a>
        </div>
    </section>

    <!-- Products -->
    <section id="products">
        <h2>Our Products</h2>

        <div class="product-container">

            <div class="product">
                <img src="https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=500" alt="T-shirt">
                <h3>Casual T-Shirt</h3>
                <p>₹499</p>
                <button>Buy Now</button>
            </div>

            <div class="product">
                <img src="https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=500" alt="Shoes">
                <h3>Sports Shoes</h3>
                <p>₹1,299</p>
                <button>Buy Now</button>
            </div>

            <div class="product">
                <img src="https://images.unsplash.com/photo-1548036328-c9fa89d128fa?w=500" alt="Handbag">
                <h3>Stylish Handbag</h3>
                <p>₹899</p>
                <button>Buy Now</button>
            </div>

        </div>
    </section>

    <!-- About -->
    <section id="about" class="about">
        <h2>About Us</h2>
        <p>StyleHub is an online shopping website that provides
        fashionable products at affordable prices.</p>
    </section>

    <!-- Contact -->
    <section id="contact">
        <h2>Contact Us</h2>
        <p>Email: support@stylehub.com</p>
        <p>Phone: +91 9876543210</p>
    </section>

    <!-- Account -->
    <section id="account" class="account">
        <h2>User Account</h2>
        <input type="text" placeholder="Enter Username">
        <input type="password" placeholder="Enter Password">
        <button>Login</button>
    </section>

    <!-- Footer -->
    <footer>
        <p>Follow Us: Instagram | Facebook | Twitter</p>
        <p>© 2026 StyleHub. All Rights Reserved.</p>
    </footer>

</body>
</html>

style.css


* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
    scroll-behavior: smooth;
}

body {
    background-color: #f5f5f5;
    color: #333;
}

/* Header */
header {
    background-color: #222;
    color: white;
    padding: 20px 8%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
}

header h1 {
    color: #ff9800;
}

nav {
    display: flex;
    gap: 25px;
    flex-wrap: wrap;
}

nav a {
    color: white;
    text-decoration: none;
    transition: 0.3s;
}

nav a:hover {
    color: #ff9800;
}

/* Home */
.hero {
    height: 350px;
    background: linear-gradient(90deg, #222, #555);
    color: white;
    display: flex;
    justify-content: center;
    align-items: center;
    text-align: center;
}

.hero h2 {
    font-size: 40px;
    margin-bottom: 15px;
}

.hero p {
    margin-bottom: 25px;
}

.btn {
    background: #ff9800;
    color: white;
    padding: 12px 25px;
    text-decoration: none;
    border-radius: 5px;
}

/* Products */
section {
    padding: 45px 8%;
    text-align: center;
}

section h2 {
    margin-bottom: 25px;
}

.product-container {
    display: flex;
    justify-content: center;
    gap: 25px;
    flex-wrap: wrap;
}

.product {
    background: white;
    padding: 15px;
    width: 250px;
    border-radius: 10px;
    box-shadow: 0 3px 10px #ccc;
    transition: 0.3s;
}

.product:hover {
    transform: translateY(-8px);
}

.product img {
    width: 100%;
    height: 180px;
    object-fit: cover;
    border-radius: 8px;
}

.product h3 {
    margin: 12px 0;
}

.product p {
    color: #e67e22;
    font-weight: bold;
    margin-bottom: 12px;
}

button {
    background: #222;
    color: white;
    padding: 10px 20px;
    border: none;
    border-radius: 5px;
    cursor: pointer;
    transition: 0.3s;
}

button:hover {
    background: #ff9800;
}

/* About */
.about {
    background: #fff;
}

/* Account */
.account {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 12px;
}

.account input {
    width: 280px;
    padding: 12px;
    border: 1px solid #ccc;
    border-radius: 5px;
}

/* Footer */
footer {
    background: #222;
    color: white;
    text-align: center;
    padding: 25px;
    line-height: 2;
}

/* Mobile Responsive */
@media (max-width: 600px) {
    header {
        flex-direction: column;
        gap: 15px;
    }

    nav {
        justify-content: center;
        gap: 15px;
    }

    .hero h2 {
        font-size: 28px;
    }
}
```

## OUTPUT
![alt text](<Screenshot 2026-12-03 204828.png>)
![alt text](<Screenshot 2026-12-03 204849.png>)
![alt text](<Screenshot 2026-12-03 204902.png>)


## RESULT
The program for creating commercial website using CSS Flexbox is executed successfully.

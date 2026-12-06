# EXPERIMENT 5 - ROYAL SPICE RESTAURANT WEBSITE

## AIM
To design and develop a restaurant website using HTML and CSS.

## DESIGN STEPS
1. Create the home page.
2. Create the food menu page.
3. Create the administration page.
4. Create the contact page.
5. Apply CSS styling to all pages.
6. Test all pages using a web browser.
7. Upload the project to GitHub.

## PROGRAM

### 1. Home Page
[View index.html](index.html)

### 2. Menu Page
[View menu.html](menu.html)

### 3. Administration Page
[View administration.html](administration.html)

### 4. Contact Page
[View contact.html](contact.html)

### 5. CSS Styling
[View style.css](style.css)

## OUTPUT

![Royal Spice Restaurant Website](Exp5.png)

## RESULT
Thus, the Royal Spice restaurant website was successfully designed and developed using HTML and CSS.
<details>
<summary>Home Page - View Program Code</summary>

```html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ROYAL SPICE - Home</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>ROYAL SPICE</h1>
    <p>Delicious Food, Wonderful Taste!</p>
</header>

<nav>
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="administration.html">Administration</a>
    <a href="contact.html">Contact</a>
</nav>

<section class="banner">
    <h2>Welcome to ROYAL SPICE</h2>
    <p>Enjoy delicious food with your family and friends.</p>
</section>

<div class="container">
    <h2>About Our Restaurant</h2>
    <p>
        Welcome to ROYAL SPICE! We serve delicious and freshly
        prepared food using quality ingredients. Our restaurant
        provides a comfortable atmosphere and friendly service.
        Come and enjoy a wonderful dining experience with us.
    </p>

    <h2>Our Specialities</h2>

    <div class="cards">
        <div class="card">
            <img src="https://images.unsplash.com/photo-1565557623262-b51c2513a641?auto=format&fit=crop&w=600&q=80" alt="Indian curry">
            <h3>Indian Meals</h3>
            <p>Traditional and tasty Indian food.</p>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1513104890138-7c749659a591?auto=format&fit=crop&w=600&q=80" alt="Pizza">
            <h3>Pizza</h3>
            <p>Freshly prepared delicious pizza.</p>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?auto=format&fit=crop&w=600&q=80" alt="Burger">
            <h3>Burgers</h3>
            <p>Fresh and tasty burgers.</p>
        </div>
    </div>
</div>

<footer>
    <p>&copy; 2026 ROYAL SPICE. All Rights Reserved.</p>
</footer>

</body>
</html>


```
</details>

<details>
<summary>Menu Page - View Program Code</summary>

```html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Royal Spice - Menu</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>ROYAL SPICE</h1>
    <p>Delicious Food, Wonderful Taste!</p>
</header>

<nav>
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="administration.html">Administration</a>
    <a href="contact.html">Contact</a>
</nav>

<div class="container">
    <h2>Our Food Menu</h2>

    <div class="cards">
        <div class="card">
            <img src="https://images.unsplash.com/photo-1565557623262-b51c2513a641?auto=format&fit=crop&w=600&q=80" alt="Chicken curry">
            <h3>Chicken Curry</h3>
            <p class="price">â‚¹180</p>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?auto=format&fit=crop&w=600&q=80" alt="Pizza">
            <h3>Veg Pizza</h3>
            <p class="price">â‚¹220</p>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?auto=format&fit=crop&w=600&q=80" alt="Burger">
            <h3>Chicken Burger</h3>
            <p class="price">â‚¹150</p>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1559847844-5315695dadae?auto=format&fit=crop&w=600&q=80" alt="Biryani">
            <h3>Chicken Biryani</h3>
            <p class="price">â‚¹200</p>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1569718212165-3a8278d5f624?auto=format&fit=crop&w=600&q=80" alt="Noodles">
            <h3>Veg Noodles</h3>
            <p class="price">â‚¹130</p>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1601050690597-df0568f70950?auto=format&fit=crop&w=600&q=80" alt="Samosa">
            <h3>Samosa</h3>
            <p class="price">â‚¹40</p>
        </div>
    </div>
</div>

<footer>
    <p>&copy; 2026 Royal Spice. All Rights Reserved.</p>
</footer>

</body>
</html>


```
</details>

<details>
<summary>Administration Page - View Program Code</summary>

```html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Royal Spice - Administration</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>ROYAL SPICE</h1>
    <p>Our Administration Team</p>
</header>

<nav>
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="administration.html">Administration</a>
    <a href="contact.html">Contact</a>
</nav>

<div class="container">
    <h2>Meet Our Team</h2>

    <div class="cards">
        <div class="card">
            <img src="https://randomuser.me/api/portraits/men/32.jpg" alt="Manager">
            <h3>Arun Kumar</h3>
            <p>General Manager</p>
        </div>

        <div class="card">
            <img src="https://randomuser.me/api/portraits/women/44.jpg" alt="Operations manager">
            <h3>Priya Sharma</h3>
            <p>Operations Manager</p>
        </div>

        <div class="card">
            <img src="https://randomuser.me/api/portraits/men/45.jpg" alt="Head chef">
            <h3>Rahul Dev</h3>
            <p>Head Chef</p>
        </div>

        <div class="card">
            <img src="https://randomuser.me/api/portraits/women/68.jpg" alt="HR manager">
            <h3>Ananya Rao</h3>
            <p>Human Resources Manager</p>
        </div>

        <div class="card">
            <img src="https://randomuser.me/api/portraits/men/52.jpg" alt="Finance manager">
            <h3>Vikram Singh</h3>
            <p>Finance Manager</p>
        </div>

        <div class="card">
            <img src="https://randomuser.me/api/portraits/women/65.jpg" alt="Customer relations manager">
            <h3>Meera Nair</h3>
            <p>Customer Relations Manager</p>
        </div>
    </div>
</div>

<footer>
    <p>&copy; 2026 Royal Spice. All Rights Reserved.</p>
</footer>

</body>
</html>


```
</details>

<details>
<summary>Contact Page - View Program Code</summary>

```html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Royal Spice - Contact</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>ROYAL SPICE</h1>
    <p>We Would Love to Hear From You!</p>
</header>

<nav>
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="administration.html">Administration</a>
    <a href="contact.html">Contact</a>
</nav>

<div class="container">
    <h2>Contact Us</h2>

    <table>
        <tr>
            <th>Details</th>
            <th>Information</th>
        </tr>
        <tr>
            <td>Restaurant Name</td>
            <td>Royal Spice</td>
        </tr>
        <tr>
            <td>Address</td>
            <td>Chennai, Tamil Nadu</td>
        </tr>
        <tr>
            <td>Phone</td>
            <td>9876543210 (Sample)</td>
        </tr>
        <tr>
            <td>Email</td>
            <td>royalspice@example.com (Sample)</td>
        </tr>
        <tr>
            <td>Opening Hours</td>
            <td>10:00 AM - 10:00 PM</td>
        </tr>
    </table>

    <h2>Send Us a Message</h2>

    <form>
        <p>
            <label>Your Name:</label><br>
            <input type="text" placeholder="Enter your name" required>
        </p>

        <p>
            <label>Your Email:</label><br>
            <input type="email" placeholder="Enter your email" required>
        </p>

        <p>
            <label>Your Message:</label><br>
            <textarea rows="5" placeholder="Write your message" required></textarea>
        </p>

        <button type="submit">Submit</button>
    </form>
</div>

<footer>
    <p>&copy; 2026 Royal Spice. All Rights Reserved.</p>
</footer>

</body>
</html>


```
</details>

<details>
<summary>CSS Styling - View Program Code</summary>

```css

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #fffaf0;
    color: #333;
}

header {
    background: #7b241c;
    color: white;
    text-align: center;
    padding: 22px 10px;
}

header h1 {
    margin: 0;
    font-size: 30px;
}

header p {
    margin: 7px 0 0;
}

nav {
    background: #e67e22;
    text-align: center;
    padding: 12px 5px;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 0 13px;
    font-weight: bold;
}

nav a:hover {
    text-decoration: underline;
}

.banner {
    min-height: 250px;
    padding: 65px 20px;
    text-align: center;
    color: white;
    background:
        linear-gradient(rgba(0,0,0,.45), rgba(0,0,0,.45)),
        url('https://images.unsplash.com/photo-1546549032-9571cd6b27df?auto=format&fit=crop&w=1400&q=80')
        center/cover;
}

.banner h2 {
    font-size: 34px;
    margin: 0 0 10px;
}

.container {
    width: 90%;
    max-width: 1000px;
    margin: 25px auto;
}

h2 {
    color: #7b241c;
}

.cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
    gap: 18px;
}

.card {
    background: white;
    border: 1px solid #ead7c5;
    border-radius: 6px;
    padding: 15px;
    text-align: center;
}

.card img {
    width: 100%;
    height: 145px;
    object-fit: cover;
    border-radius: 4px;
}

.card h3 {
    margin: 10px 0 5px;
    color: #7b241c;
}

.price {
    color: #d35400;
    font-weight: bold;
}

footer {
    background: #7b241c;
    color: white;
    text-align: center;
    padding: 15px;
    margin-top: 35px;
}

table {
    width: 100%;
    border-collapse: collapse;
    background: white;
}

th, td {
    border: 1px solid #d9b99b;
    padding: 10px;
    text-align: left;
}

th {
    background: #f5cba7;
}

@media (max-width: 600px) {
    nav a {
        display: inline-block;
        margin: 5px 8px;
    }

    .banner h2 {
        font-size: 26px;
    }
}


```
</details>






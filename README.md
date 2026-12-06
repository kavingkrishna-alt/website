# Ex.05 Restaurant Website
# Date:27/11/2026
# AIM:
To develop a static Restaurant website to display the food items and services provided by them.

# DESIGN STEPS:
## Step 1:
Requirement collection.

## Step 2:
Creating the layout using HTML and CSS.

## Step 3:
Updating the sample content.

## Step 4:
Choose the appropriate style and color scheme.

## Step 5:
Validate the layout in various browsers.

## Step 6:
Validate the HTML code.

## Step 7:
Publish the website in the given URL.

# PROGRAM:
## css
```
body {
    background-color: wheat;
    font-family: Georgia, serif;
    margin: 0;
    color: #682222;
}

header {
    width: 92%;
    margin: 25px auto;
}

.logo {
    text-align: center;
    color: #405b50;
    padding: 15px;
}

.logo h1 {
    display: inline-block;
    letter-spacing: 8px;
    font-size: 32px;
    margin-left: 15px;
}

.lemon {
    display: inline-block;
    font-size: 65px;
    vertical-align: middle;
}

nav {
    background-color: #333;
    border-radius: 18px;
    padding: 18px;
    display: flex;
    justify-content: space-around;
    flex-wrap: wrap;
}

nav a {
    color: white;
    text-decoration: none;
    font-size: 20px;
    font-weight: bold;
    padding: 5px;
}

nav a:hover {
    color: #f4c879;
}

.banner {
    width: 86%;
    margin: 30px auto 20px;
    padding: 35px 25px;
    border-radius: 20px;
    color: white;
    background-image: linear-gradient(rgba(0,0,0,0.35), rgba(0,0,0,0.35)), url("https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?w=1400");
    background-size: cover;
    background-position: center;
}

.banner h2 {
    font-size: 36px;
}

.banner p {
    font-size: 16px;
    line-height: 1.6;
}

.home-cards {
    width: 92%;
    margin: 20px auto;
    display: flex;
    gap: 20px;
}

.home-card {
    background-color: #f8e7d1;
    padding: 20px;
    border-radius: 20px;
    width: 33.33%;
}

.home-card img {
    width: 100%;
    height: 180px;
    object-fit: cover;
    margin: 10px 0;
}

.home-card h2 {
    font-size: 25px;
}

.home-card p {
    line-height: 1.5;
}

.home-card a {
    color: #244f42;
    font-weight: bold;
}

.hours {
    text-align: center;
}

.page {
    width: 90%;
    margin: 35px auto;
    min-height: 450px;
}

.page h2 {
    text-align: center;
    color: #405b50;
    font-size: 32px;
}

.intro {
    text-align: center;
    margin-bottom: 30px;
}

.food-grid, .team-grid {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 20px;
}

.food, .person {
    background-color: #f8e7d1;
    width: 22%;
    min-width: 210px;
    padding: 12px;
    border-radius: 15px;
    text-align: center;
}

.food img {
    width: 100%;
    height: 150px;
    object-fit: cover;
    border-radius: 10px;
}

.person img {
    width: 130px;
    height: 130px;
    object-fit: cover;
    border-radius: 50%;
}

.food h3, .person h3 {
    color: #405b50;
}

.contact-box {
    background-color: #f8e7d1;
    width: 65%;
    margin: 20px auto;
    padding: 30px;
    border-radius: 15px;
    line-height: 2;
}

footer {
    background-color: #405b50;
    color: white;
    text-align: center;
    padding: 15px;
    margin-top: 30px;
}

@media screen and (max-width: 700px) {
    .logo h1 {
        font-size: 22px;
        letter-spacing: 3px;
    }

    nav {
        gap: 10px;
    }

    nav a {
        font-size: 16px;
    }

    .home-cards {
        display: block;
    }

    .home-card {
        width: 100%;
        margin-bottom: 15px;
    }

    .food, .person {
        width: 90%;
    }

    .contact-box {
        width: 90%;
    }
}

```
##menu.html
```
**<!DOCTYPE html>
<html>
<head>
    <title>Little Lemon - Menu</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <div class="logo"><div class="lemon">🍋</div><h1>LITTLE LEMON</h1></div>
        <nav>
            <a href="index.html">Home</a>
            <a href="menu.html">Menu</a>
            <a href="administration.html">Administration</a>
            <a href="contact.html">Contact Us</a>
        </nav>
    </header>

    <main class="page">
        <h2>Our Food Menu</h2>
        <p class="intro">Fresh, tasty and prepared with care.</p>
        <section class="food-grid">
            <div class="food"><img src="https://images.unsplash.com/photo-1473093295043-cdd812d0e601?w=500"><h3>Veg Pasta</h3><p>₹180</p></div>
            <div class="food"><img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=500"><h3>Cheese Burger</h3><p>₹150</p></div>
            <div class="food"><img src="https://images.unsplash.com/photo-1513104890138-7c749659a591?w=500"><h3>Margherita Pizza</h3><p>₹220</p></div>
            <div class="food"><img src="https://images.unsplash.com/photo-1546069901-ba9599a7e63c?w=500"><h3>Fresh Salad</h3><p>₹120</p></div>
            <div class="food"><img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?w=500"><h3>Paneer Pizza</h3><p>₹240</p></div>
            <div class="food"><img src="https://images.unsplash.com/photo-1559847844-5315695dadae?w=500"><h3>Grilled Sandwich</h3><p>₹130</p></div>
            <div class="food"><img src="https://images.unsplash.com/photo-1569718212165-3a8278d5f624?w=500"><h3>Noodles</h3><p>₹160</p></div>
            <div class="food"><img src="https://images.unsplash.com/photo-1565958011703-44f9829ba187?w=500"><h3>Chocolate Cake</h3><p>₹100</p></div>
            <div class="food"><img src="https://images.unsplash.com/photo-1551024506-0bccd828d307?w=500><h3>Donut</h3><p>₹80</p></div>
            <div class="food"><img src="https://images.unsplash.com/photo-1574071318508-1cdbab80d002?w=500"><h3>Garlic Bread</h3><p>₹90</p></div>
            <div class="food"><img src="https://images.unsplash.com/photo-1551782450-a2132b4ba21d?w=500"><h3>Chicken Burger</h3><p>₹190</p></div>
            <div class="food"><img src="https://images.unsplash.com/photo-1540189549336-e6e99c3679fe?w=500"><h3>Fruit Bowl</h3><p>₹110</p></div>
        </section>
    </main>

    <footer><p>Little Lemon Restaurant | Designed by Kavin krishna G</p></footer>
</body>
</html>
**
```
```
<!DOCTYPE html>
<html>
<head>
    <title>Little Lemon - Menu</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <div class="logo"><div class="lemon">🍋</div><h1>LITTLE LEMON</h1></div>
        <nav>
            <a href="index.html">Home</a>
            <a href="menu.html">Menu</a>
            <a href="administration.html">Administration</a>
            <a href="contact.html">Contact Us</a>
        </nav>
    </header>

    <main class="page">
        <h2>Our Food Menu</h2>
        <p class="intro">Fresh, tasty and prepared with care.</p>
        <section class="food-grid">
            <div class="food"><img src="https://images.unsplash.com/photo-1473093295043-cdd812d0e601?w=500"><h3>Veg Pasta</h3><p>₹180</p></div>
            <div class="food"><img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=500"><h3>Cheese Burger</h3><p>₹150</p></div>
            <div class="food"><img src="https://images.unsplash.com/photo-1513104890138-7c749659a591?w=500"><h3>Margherita Pizza</h3><p>₹220</p></div>
            <div class="food"><img src="https://images.unsplash.com/photo-1546069901-ba9599a7e63c?w=500"><h3>Fresh Salad</h3><p>₹120</p></div>
            <div class="food"><img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?w=500"><h3>Paneer Pizza</h3><p>₹240</p></div>
            <div class="food"><img src="https://images.unsplash.com/photo-1559847844-5315695dadae?w=500"><h3>Grilled Sandwich</h3><p>₹130</p></div>
            <div class="food"><img src="https://images.unsplash.com/photo-1569718212165-3a8278d5f624?w=500"><h3>Noodles</h3><p>₹160</p></div>
            <div class="food"><img src="https://images.unsplash.com/photo-1565958011703-44f9829ba187?w=500"><h3>Chocolate Cake</h3><p>₹100</p></div>
            <div class="food"><img src="https://images.unsplash.com/photo-1551024506-0bccd828d307?w=500><h3>Donut</h3><p>₹80</p></div>
            <div class="food"><img src="https://images.unsplash.com/photo-1574071318508-1cdbab80d002?w=500"><h3>Garlic Bread</h3><p>₹90</p></div>
            <div class="food"><img src="https://images.unsplash.com/photo-1551782450-a2132b4ba21d?w=500"><h3>Chicken Burger</h3><p>₹190</p></div>
            <div class="food"><img src="https://images.unsplash.com/photo-1540189549336-e6e99c3679fe?w=500"><h3>Fruit Bowl</h3><p>₹110</p></div>
        </section>
    </main>

    <footer><p>Little Lemon Restaurant | Designed by Kavin krishna G</p></footer>
</body>
</html>
```
```
<!DOCTYPE html>
<html>
<head>
    <title>Little Lemon - Contact Us</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <div class="logo"><div class="lemon">🍋</div><h1>LITTLE LEMON</h1></div>
        <nav>
            <a href="index.html">Home</a>
            <a href="menu.html">Menu</a>
            <a href="administration.html">Administration</a>
            <a href="contact.html">Contact Us</a>
        </nav>
    </header>

    <main class="page">
        <h2>Contact Us</h2>
        
        <div class="contact-box">
            <h3>Little Lemon Restaurant</h3>
            <p><b>Address:</b> 12, saveetha engineering college,poonamalle, Chennai, Tamil Nadu, India</p>
            <p><b>Phone:</b> +91 98765 43210</p>
            <p><b>Email:</b> littlelemon@example.com</p>
            <p><b>Opening Hours:</b> Monday to Sunday, 10am - 10pm</p>
        </div>
    </main>

    <footer><p>Little Lemon Restaurant | Designed by Kavin krishna G</p></footer>
</body>
</html>
```<!DOCTYPE html>
<html>
<head>
    <title>Little Lemon - Administration</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <div class="logo"><div class="lemon"></div><h1>LITTLE LEMON</h1></div>
        <nav>
            <a href="index.html">Home</a>
            <a href="menu.html">Menu</a>
            <a href="administration.html">Administration</a>
            <a href="contact.html">Contact Us</a>
        </nav>
    </header>

    <main class="page">
        <h2>Our Administration Team</h2>
        <p class="intro">Meet the people who make Little Lemon special.</p>
        <section class="team-grid">
            <div class="person"><img src="https://i.pravatar.cc/300?img=12" alt="Manager"><h3>Stefy cool</h3><p>Restaurant Manager</p></div>
            <div class="person"><img src="https://i.pravatar.cc/300?img=47" alt="Head Chef"><h3>Berlin maartlin</h3><p>Head Chef</p></div>
            <div class="person"><img src="https://i.pravatar.cc/300?img=13" alt="Assistant Manager"><h3>Jason roy</h3><p>Assistant Manager</p></div>
            <div class="person"><img src="https://i.pravatar.cc/300?img=44" alt="Receptionist"><h3>Lucia caminos</h3><p>Receptionist</p></div>
            <div class="person"><img src="https://i.pravatar.cc/300?img=14" alt="Kitchen Supervisor"><h3>Bruce waaynee</h3><p>Kitchen Supervisor</p></div>
            <div class="person"><img src="https://i.pravatar.cc/300?img=49" alt="Accounts Manager"><h3>Divya Mohan</h3><p>Accounts Manager</p></div>
        </section>
    </main>

    <footer><p>Little Lemon Restaurant | Designed by  Stylishh kavin krishna G</p></footer>
</body>
</html>
```


# OUTPUT:
<img width="1541" height="890" alt="Screenshot 2026-12-06 232058" src="https://github.com/user-attachments/assets/f27ae512-c4e4-4db7-b6ef-a70ce20a4335" />
<img width="1873" height="1075" alt="Screenshot 2026-12-06 232109" src="https://github.com/user-attachments/assets/98587a8b-083f-4af1-9068-6bf8885f6404" />


# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.

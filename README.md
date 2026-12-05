# Ex.05 Complex Problem: Restaurant Website
## Date:5-12-2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
```
home.html

<html>
<head >
  <title>Restaurant</title>
  <link rel="stylesheet" href="/static/home.css">
</head>
<body>
    <header>
   <div class="nav">
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </div>
    </header>
     <h1 align="left">JB Restaurant</h1>
     <h1 align="left"> Eat Food Live Happily</h1>
    
    <div class="pics">
        <img src="/static/restaurantphoto.png">
    </div>

    <div class="footer">&copy; KARTHIKEYAN J (26009634)</div>
</body>
</html>
```
```
home.css

body {
    margin: 0;
    min-height: 100vh;
    background-image: url("restaurantphoto.png");
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    background-attachment: fixed;
}
.nav
{
    background-color: rgb(192, 226, 255);
    border: 5px;
    width: 100%;
    padding: 10px;
    display: flex;
    align-items: center;
}
.nav a 
{ 
    color: rgb(139, 0, 32); 
    margin: 0 20px; 
}
.footer 
{ 
    background-color: rgb(191, 80, 255); 
    color: black; 
    width: 100%; 
    text-align: center; 
    padding: 3px; 
    position: fixed; 
    bottom: 0; 
}
h1 
{ 
    color: rgb(245, 245, 245); 
    font-size: 80px; 
    margin: 80px  20px; 
}
h2 
{ 
    font-weight: normal; 
    font-size: 35px; 
    margin:25px; 
}
p 
{ 
    text-align: center; 
    font-size: 18px; 
}
.pics 
{ 
    text-align: center; 
}
.pics img 
{ 
    width: 100% ;
    height: 100vh;
    margin:0; 
}
```
```
menu.html


<html>
<head>
  <title>MENU</title>
  <link rel="stylesheet" href="menu.css">
</head>


<body>
  <div class="nav">
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </div>

  <h1 align="center">MENU</h1>

  <div class="menu-items">
    <div class="card">
        <img src="biriyani.png">
        <h2>Biriyani</h2>
        <p>Rs.250</p>
    </div>
    <div class="card">
        <img src="dosa.png">
        <h2>Dosa</h2>
        <p>Rs.60</p>
    </div>
    <div class="card">
        <img src="naan.png">
        <h2>Naan</h2>
        <p>Rs.70</p>
    </div>
  <div class="footer">&copy; KARTHIKEYAN J (26009634)</div>
</body>
</html>
```
```
menu.css


body 
{
    margin: 0;
    background-image: url("restaurantphoto.png");
    background-size: cover;  
    color: rgb(0, 123, 255);
} 
.nav 
{  
    background-color: rgb(192, 226, 255);
    border: 5px;
    width: 100%;
    padding: 10px;
    display: flex;
    justify-content: flex-end;
    align-items: center;
}
.nav a 
{ 
    color:blue(139, 0, 109); 
    margin: 0 20px; 
}
.footer 
{ 
    background-color: coral; 
    color: black; 
    width: 100%; 
    text-align: center; 
    padding: 3px; 
    position: fixed; 
    bottom: 0; 
}
h1 
{ 
    color: whitesmoke; 
    font-size: 80px; 
    margin: 80px 20px; 
}
h2 
{ 
    font-weight: normal; 
    font-size: 35px; 
    margin:25px;
}
p 
{ 
    text-align: center; 
    font-size: 18px;
}
.menu-items
{
    display: flex;;
    justify-content: space-around;
    gap: 30px;
    margin-top: 200px;
}
.card img
{
    width: 200px; 
    height: 100px; 
    margin: 20px;   
}
.card
{
    background-color:white;
    width: 200px;
    padding: 50px;
    text-align: center;
}
```
```
admin.html

<html>
<head>
  <title>ADMIN</title>
  <link rel="stylesheet" href="admin.css">
</head>

<body>
  <div class="nav">
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </div>

<h1 align="center"><i>ADMIN</i></h1>
  <div class="cards">
    <div class="card" align="center"><img src="karthi.png" ><h3>KARTHI</h3><p>FOUNDER</p></div>
    <div class="card" align="center"><img src="vijay.png" ><h3>VIJAY</h3><p>CO FOUNDER</p></div>
    <div class="card" align="center"><img src="sk.png" ><h3>SK</h3><p>MANAGER</p></div>
    <div class="card" align="center"><img src="jaddu.png" ><h3>JADEJA </h3><p>Executive Chef</p></div>
  </div>
<div class="footer">&copy; KARTHIKEYAN J (26009634)</div>
</body>
</html>
```
```
admin.css

body 
{
    margin: 0;
    background-image: url("restaurantphoto.png");
    background-size: cover; 
    background-attachment: fixed;   
}
.nav 
{ 
    background-color: rgb(192, 255, 194); 
    border: 5px; 
    width: 100%; 
    padding: 10px; 
    display: flex;
    justify-content: flex-end; 
    top: 0;
}
.nav a 
{ 
    color: darkblue; 
    margin: 0 20px; 
}
.footer 
{ 
    background-color: rgb(80, 133, 255); 
    color: black; 
    width: 100%; 
    text-align: center; 
    padding: 3px; 
    position: fixed; 
    bottom: 0; 
}
h1 
{ 
    color: whitesmoke; 
    font-size: 80px; 
    margin: 80 0 0 20px; 
}
h2 
{ 
    font-weight: normal; 
    font-size: 35px; 
    margin: 0 0 0 25px; 
}
p 
{ 
    text-align: center; 
    font-size: 18px; 
}
.cards {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 30px;
    padding-bottom: 60px;
}
.card {
    background: blueviolet;
    text-align: center;
    font-size: 18px;
    border-radius: 10px;
    padding: 20px;
    width: 150px;
    border: 3px rebeccapurple;
}
.card img {
    width: 150px;
    height: 300px;
    object-fit: cover;
    border-radius: 10px;
}
.pics 
{ 
    text-align: center; 
}
.pics img 
{ 
    width: 400px; 
    height: 200px; 
    margin: 20px; 
}
```
```
contact.html

<html>
<head>
  <title>Contact</title>
  <link rel="stylesheet" href="contact.css">
</head>

<body>
  <div class="nav">
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </div>
  <h1 align="center">CONTACT DETAILS</h1>
  <div class="info">
    <p>TVK nagar Busstop,chennai-82</p>
    <h3><p>PHONE</p><p>xxxxxxxxxx</p></h3>
    <h2><p>EmailId</p></h2>
    <p>sample@gmail.com</p>
  </div>

  <div class="footer">&copy; KARTHIKEYAN J (26009634)</div>
</body>
</html>
```
```
contact.css

body 
{
    margin: 0;
    background-image: url("contact\ bg.png");
    background-size: cover; 
    background-attachment: fixed;  
    color: rgb(0, 26, 255); 
}
.nav 
{ 
    background-color: rgb(255, 192, 192); 
    border: 5px; 
    width: 100%; 
    padding: 10px; 
    display: flex; 
    justify-content: flex-end;
    top: 0;
}
.nav a 
{ 
    color: darkblue; 
    margin: 0 20px; 
}
.footer 
{ 
    background-color: rgb(255, 80, 80); 
    color: black; 
    width: 100%; 
    text-align: center; 
    padding: 3px; 
    position: fixed; 
    bottom: 0; 
}


h1 
{ 
    color: rgb(96, 63, 63); 
    font-size: 80px; 
    margin: 80 0 0 20px; 
}
h2 
{ 
    font-weight: normal; 
    font-size: 45px; 
    margin: 25px; 
}
p 
{ 
    text-align: center; 
    font-size: 30px; 
}
.pics 
{ 
    text-align: center; 
}
.pics img 
{ 
    width: 400px; 
    height: 200px; 
    margin: 20px; 
}

```

## OUTPUT:

<img width="1920" height="1080" alt="Screenshot (104)" src="https://github.com/user-attachments/assets/3529a25c-5f9a-4d71-8730-1839a86bfacd" />
<img width="1920" height="1080" alt="Screenshot (105)" src="https://github.com/user-attachments/assets/0b3091d9-b31a-4a6d-8a15-77ad835e95cd" />
<img width="1920" height="1080" alt="Screenshot (106)" src="https://github.com/user-attachments/assets/6439741c-c855-49c8-a5f1-ea091b18e784" />
<img width="1920" height="1080" alt="Screenshot (107)" src="https://github.com/user-attachments/assets/ca807235-79bf-4981-8fb9-74e239550c9f" />



## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.

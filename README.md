# Ex.07 Restaurant Website
## Date: 03-12-2026
## Reference no: 26014761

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
Publish the website in the given URL.

## PROGRAM:
~~~
*{box-sizing:border-box;margin:0;padding:0}
body{background:#F7F4EB;color:#231F20;font-family:Georgia,serif;max-width:1080px;margin:auto;padding:20px}
header{display:flex;justify-content:center;align-items:center;gap:18px;padding:18px 0 26px}
header svg{width:60px;height:70px}
header h1{font-size:2.4rem;letter-spacing:7px;color:#2E5A44}
nav{background:#2E5A44;border-radius:14px;padding:12px 24px;margin-bottom:28px}
nav ul{list-style:none;display:flex;justify-content:space-around;flex-wrap:wrap;gap:10px}
nav a{color:#F7F4EB;text-decoration:none;font-family:monospace;font-size:1.2rem;font-weight:bold;padding:4px 14px;border-radius:8px}
nav a:hover,nav a.active{background:#D97724;color:#fff}
.banner{background:linear-gradient(rgba(0,0,0,.55),rgba(0,0,0,.55)),url('https://images.unsplash.com/photo-1414235077428-338989a2e8c0?auto=format&fit=crop&w=1200&q=80') center/cover;border-radius:18px;padding:42px 32px;color:#fff;margin-bottom:28px}
.banner h2{font-size:2.3rem;margin-bottom:12px}
.banner p{font-size:.95rem;max-width:820px;line-height:1.5}
.grid-3{display:grid;grid-template-columns:repeat(3,1fr);gap:24px;margin-bottom:36px}
.card,.box{background:#EAE3D2;border-radius:18px;padding:22px}
.card{display:flex;flex-direction:column;justify-content:space-between}
.card h3,.box h3{font-size:1.45rem;color:#2E5A44;margin-bottom:14px}
.card img{width:100%;height:185px;object-fit:cover;border-radius:6px;margin-bottom:14px}
.card p{font-size:.9rem;line-height:1.5;margin-bottom:14px}
.card a{color:#D97724;font-weight:bold;font-size:.9rem}
.hours{margin-left:24px;font-size:.9rem;line-height:1.7}
.title{text-align:center;font-size:1.9rem;color:#2E5A44;border-bottom:2px solid #D97724;padding-bottom:8px;margin-bottom:24px}
.menu-card img{width:100%;height:150px;object-fit:cover;border-radius:10px;margin-bottom:10px}
.row{display:flex;justify-content:space-between;align-items:center;margin-bottom:6px}
.price{background:#D97724;color:#fff;padding:2px 9px;border-radius:10px;font-size:.85rem;font-weight:bold}
.admin-card{text-align:center}
.admin-card img{width:125px;height:125px;object-fit:cover;border-radius:50%;border:3px solid #D97724;margin-bottom:12px}
.role{color:#D97724;font-family:monospace;font-weight:bold;margin:4px 0 8px}
.contact-grid{display:grid;grid-template-columns:1fr 1fr;gap:26px;margin-bottom:36px}
.contact-grid p{margin-bottom:14px;line-height:1.5}
label{display:block;font-weight:bold;margin-bottom:4px;color:#2E5A44}
input,textarea{width:100%;padding:9px;margin-bottom:12px;border:1px solid #2E5A44;border-radius:8px;background:#F7F4EB;font-family:inherit}
button{background:#2E5A44;color:#fff;border:none;padding:10px 22px;border-radius:8px;font-weight:bold;cursor:pointer}
button:hover{background:#D97724}
.foot-top{display:flex;justify-content:space-between;align-items:flex-start;margin-bottom:14px}
.foot-box{border:2px solid #2E5A44;padding:6px;display:inline-flex}
.foot-box svg{width:30px;height:36px}
.foot-line{width:55%;border-top:2px solid #2E5A44;margin-top:4px}
.credit{text-align:center;font-size:.9rem;color:#3B6E8C}
.credit span{color:#D97724;font-weight:bold}
@media(max-width:780px){.grid-3,.contact-grid{grid-template-columns:1fr}}

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width,initial-scale=1.0">
  <title>Olive &amp; Ember | Administration</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <svg viewBox="0 0 64 74"><path d="M32 6C15 18 12 44 32 68 52 44 49 18 32 6Z" fill="#2E5A44"/><path d="M32 14v46M32 28l-11-7M32 41l11-8" stroke="#F7F4EB" stroke-width="2.5"/></svg>
    <h1>OLIVE &amp; EMBER</h1>
  </header>
  <nav><ul>
    <li><a href="index.html">Home</a></li>
    <li><a href="menu.html">Menu</a></li>
    <li><a href="administration.html" class="active">Administration</a></li>
    <li><a href="contact.html">Contact Us</a></li>
  </ul></nav>
  <main>
    <h2 class="title">Administration</h2>
    <section class="grid-3">
      <article class="box admin-card"><img src="https://images.unsplash.com/photo-1583394293214-28ded15ee548?auto=format&fit=crop&w=400&q=80" alt=""><h3>Rohan Verma</h3><div class="role">Managing Director</div><p>Leads restaurant strategy and supplier relations.</p></article>
      <article class="box admin-card"><img src="https://images.unsplash.com/photo-1577219491135-ce391730fb2c?auto=format&fit=crop&w=400&q=80" alt=""><h3>Nadia Karim</h3><div class="role">Head Chef</div><p>Directs kitchen menus, recipes, and food quality.</p></article>
      <article class="box admin-card"><img src="https://images.unsplash.com/photo-1560250097-0b93528c311a?auto=format&fit=crop&w=400&q=80" alt=""><h3>Daniel Brooks</h3><div class="role">General Manager</div><p>Manages daily operations and floor service.</p></article>
      <article class="box admin-card"><img src="https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?auto=format&fit=crop&w=400&q=80" alt=""><h3>Ananya Rao</h3><div class="role">Sous Chef</div><p>Oversees prep, baking, and line coordination.</p></article>
      <article class="box admin-card"><img src="https://images.unsplash.com/photo-1519085360753-af0119f7cbe7?auto=format&fit=crop&w=400&q=80" alt=""><h3>Samir Patel</h3><div class="role">Beverage Manager</div><p>Curates drinks, infusions, and bar stock.</p></article>
      <article class="box admin-card"><img src="https://images.unsplash.com/photo-1580489944761-15a19d654956?auto=format&fit=crop&w=400&q=80" alt=""><h3>Claire Bennett</h3><div class="role">Guest Relations Lead</div><p>Coordinates bookings, events, and guest feedback.</p></article>
    </section>
  </main>
  <footer>
    <div class="foot-top">
      <div class="foot-box"><svg viewBox="0 0 64 74"><path d="M32 6C15 18 12 44 32 68 52 44 49 18 32 6Z" fill="#2E5A44"/><path d="M32 14v46M32 28l-11-7M32 41l11-8" stroke="#F7F4EB" stroke-width="3"/></svg></div>
      <div class="foot-line"></div>
    </div>
    <p class="credit">Designed and Developed by <span>[Your Name]</span></p>
  </footer>
</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width,initial-scale=1.0">
  <title>Olive &amp; Ember | Contact Us</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <svg viewBox="0 0 64 74"><path d="M32 6C15 18 12 44 32 68 52 44 49 18 32 6Z" fill="#2E5A44"/><path d="M32 14v46M32 28l-11-7M32 41l11-8" stroke="#F7F4EB" stroke-width="2.5"/></svg>
    <h1>OLIVE &amp; EMBER</h1>
  </header>
  <nav><ul>
    <li><a href="index.html">Home</a></li>
    <li><a href="menu.html">Menu</a></li>
    <li><a href="administration.html">Administration</a></li>
    <li><a href="contact.html" class="active">Contact Us</a></li>
  </ul></nav>
  <main>
    <h2 class="title">Contact Us</h2>
    <section class="contact-grid">
      <div class="box">
        <h3>Contact Details</h3>
        <p><strong>Address:</strong> 18 Olive Grove Street, T. Nagar, Chennai 600017</p>
        <p><strong>Phone:</strong> +91 44 2815 3920</p>
        <p><strong>E-mail:</strong> contact@oliveandember.com</p>
      </div>
      <div class="box">
        <h3>Send a Message</h3>
        <form>
          <label for="n">Name</label><input id="n" type="text" required>
          <label for="e">E-mail</label><input id="e" type="email" required>
          <label for="m">Message</label><textarea id="m" rows="3" required></textarea>
          <button type="submit">Submit</button>
        </form>
      </div>
    </section>
  </main>
  <footer>
    <div class="foot-top">
      <div class="foot-box"><svg viewBox="0 0 64 74"><path d="M32 6C15 18 12 44 32 68 52 44 49 18 32 6Z" fill="#2E5A44"/><path d="M32 14v46M32 28l-11-7M32 41l11-8" stroke="#F7F4EB" stroke-width="3"/></svg></div>
      <div class="foot-line"></div>
    </div>
    <p class="credit">Designed and Developed by <span>[Your Name]</span></p>
  </footer>
</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width,initial-scale=1.0">
  <title>Olive &amp; Ember | Home</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <svg viewBox="0 0 64 74"><path d="M32 6C15 18 12 44 32 68 52 44 49 18 32 6Z" fill="#2E5A44"/><path d="M32 14v46M32 28l-11-7M32 41l11-8" stroke="#F7F4EB" stroke-width="2.5"/></svg>
    <h1>OLIVE &amp; EMBER</h1>
  </header>
  <nav><ul>
    <li><a href="index.html" class="active">Home</a></li>
    <li><a href="menu.html">Menu</a></li>
    <li><a href="administration.html">Administration</a></li>
    <li><a href="contact.html">Contact Us</a></li>
  </ul></nav>
  <main>
    <section class="banner">
      <h2>30% Off This Weekend</h2>
      <p>Enjoy wood-fired dishes, fresh pasta, and seasonal plates crafted daily with local herbs and olive oil. Visit us this Friday through Sunday to claim 30% off your dine-in order.</p>
    </section>
    <section class="grid-3">
      <article class="card"><div>
        <h3>Our New Menu</h3>
        <img src="https://images.unsplash.com/photo-1555939594-58d7cb561ad1?auto=format&fit=crop&w=600&q=80" alt="Skewers">
        <p>Explore twelve freshly prepared dishes ranging from chargrilled skewers and artisan pasta to crisp salads and desserts.</p>
      </div><a href="menu.html">See our new menu</a></article>
      <article class="card"><div>
        <h3>Book a table</h3>
        <img src="https://images.unsplash.com/photo-1512621776951-a57141f2eefd?auto=format&fit=crop&w=600&q=80" alt="Salad Bowl">
        <p>Reserve a cozy indoor table or patio spot for casual lunches, date nights, and family gatherings.</p>
      </div><a href="contact.html">Book your table now</a></article>
      <article class="card"><div>
        <h3>Opening Hours</h3>
        <img src="https://images.unsplash.com/photo-1577219491135-ce391730fb2c?auto=format&fit=crop&w=600&q=80" alt="Chef">
        <p>Join us for afternoon bites or evening dining throughout the week.</p>
        <div class="hours">Mon - Fri: 2pm - 10pm<br>Sat: 2pm - 11pm<br>Sun: 2pm - 9pm</div>
      </div></article>
    </section>
  </main>
  <footer>
    <div class="foot-top">
      <div class="foot-box"><svg viewBox="0 0 64 74"><path d="M32 6C15 18 12 44 32 68 52 44 49 18 32 6Z" fill="#2E5A44"/><path d="M32 14v46M32 28l-11-7M32 41l11-8" stroke="#F7F4EB" stroke-width="3"/></svg></div>
      <div class="foot-line"></div>
    </div>
    <p class="credit">Designed and Developed by <span>[Your Name]</span></p>
  </footer>
</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width,initial-scale=1.0">
  <title>Olive &amp; Ember | Menu</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <svg viewBox="0 0 64 74"><path d="M32 6C15 18 12 44 32 68 52 44 49 18 32 6Z" fill="#2E5A44"/><path d="M32 14v46M32 28l-11-7M32 41l11-8" stroke="#F7F4EB" stroke-width="2.5"/></svg>
    <h1>OLIVE &amp; EMBER</h1>
  </header>
  <nav><ul>
    <li><a href="index.html">Home</a></li>
    <li><a href="menu.html" class="active">Menu</a></li>
    <li><a href="administration.html">Administration</a></li>
    <li><a href="contact.html">Contact Us</a></li>
  </ul></nav>
  <main>
    <h2 class="title">Menu (12 Items)</h2>
    <section class="grid-3">
      <article class="box menu-card"><img src="https://images.unsplash.com/photo-1555939594-58d7cb561ad1?auto=format&fit=crop&w=500&q=80" alt=""><div class="row"><h3>Herb Skewers</h3><span class="price">$15</span></div><p>Chargrilled chicken skewers with rosemary and garlic.</p></article>
      <article class="box menu-card"><img src="https://images.unsplash.com/photo-1621996346565-e3dbc646d9a9?auto=format&fit=crop&w=500&q=80" alt=""><div class="row"><h3>Spicy Penne</h3><span class="price">$14</span></div><p>Penne tossed in roasted red pepper and chili tomato sauce.</p></article>
      <article class="box menu-card"><img src="https://images.unsplash.com/photo-1512621776951-a57141f2eefd?auto=format&fit=crop&w=500&q=80" alt=""><div class="row"><h3>Harvest Salad</h3><span class="price">$13</span></div><p>Greens, quinoa, avocado, cherry tomatoes, and citrus dressing.</p></article>
      <article class="box menu-card"><img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?auto=format&fit=crop&w=500&q=80" alt=""><div class="row"><h3>Stone Flatbread</h3><span class="price">$14</span></div><p>Wood-baked flatbread with mozzarella, tomato, and basil.</p></article>
      <article class="box menu-card"><img src="https://images.unsplash.com/photo-1467003909585-2f8a72700288?auto=format&fit=crop&w=500&q=80" alt=""><div class="row"><h3>Seared Salmon</h3><span class="price">$21</span></div><p>Pan-seared salmon fillet with asparagus and herb butter.</p></article>
      <article class="box menu-card"><img src="https://images.unsplash.com/photo-1544025162-d76694265947?auto=format&fit=crop&w=500&q=80" alt=""><div class="row"><h3>Lamb Chops</h3><span class="price">$25</span></div><p>Grilled lamb chops served with thyme jus and roasted potatoes.</p></article>
      <article class="box menu-card"><img src="https://images.unsplash.com/photo-1540189549336-e6e99c3679fe?auto=format&fit=crop&w=500&q=80" alt=""><div class="row"><h3>Fig &amp; Cheese Plate</h3><span class="price">$12</span></div><p>Fresh figs, creamy cheese, arugula, and toasted nuts.</p></article>
      <article class="box menu-card"><img src="https://images.unsplash.com/photo-1476124369491-e7addf5db371?auto=format&fit=crop&w=500&q=80" alt=""><div class="row"><h3>Mushroom Risotto</h3><span class="price">$17</span></div><p>Creamy Arborio rice cooked with wild mushrooms and parmesan.</p></article>
      <article class="box menu-card"><img src="https://images.unsplash.com/photo-1563379926898-05f4575a45d8?auto=format&fit=crop&w=500&q=80" alt=""><div class="row"><h3>Garlic Prawns</h3><span class="price">$18</span></div><p>Sautéed prawns in garlic olive oil, chili, and parsley.</p></article>
      <article class="box menu-card"><img src="https://images.unsplash.com/photo-1547592166-23ac45744acd?auto=format&fit=crop&w=500&q=80" alt=""><div class="row"><h3>Tomato Soup</h3><span class="price">$9</span></div><p>Slow-simmered tomato soup served with warm toasted bread.</p></article>
      <article class="box menu-card"><img src="https://images.unsplash.com/photo-1571877227200-a0d98ea607e9?auto=format&fit=crop&w=500&q=80" alt=""><div class="row"><h3>Coffee Tiramisu</h3><span class="price">$8</span></div><p>Classic layered coffee dessert topped with cocoa.</p></article>
      <article class="box menu-card"><img src="https://images.unsplash.com/photo-1551024601-bec78aea704b?auto=format&fit=crop&w=500&q=80" alt=""><div class="row"><h3>Honey Pastry Tart</h3><span class="price">$8</span></div><p>Crisp pastry tart glazed with honey and crushed nuts.</p></article>
    </section>
  </main>
  <footer>
    <div class="foot-top">
      <div class="foot-box"><svg viewBox="0 0 64 74"><path d="M32 6C15 18 12 44 32 68 52 44 49 18 32 6Z" fill="#2E5A44"/><path d="M32 14v46M32 28l-11-7M32 41l11-8" stroke="#F7F4EB" stroke-width="3"/></svg></div>
      <div class="foot-line"></div>
    </div>
    <p class="credit">Designed and Developed by <span>[Your Name]</span></p>
  </footer>
</body>
</html>
~~~

## OUTPUT:
![alt text](<Screenshot 2026-12-03 115158.png>)
![alt text](<Screenshot 2026-12-03 115311.png>)
![alt text](<Screenshot 2026-12-03 115334.png>)
![alt text](<Screenshot 2026-12-03 115358.png>)
## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.

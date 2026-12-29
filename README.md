# kram322.github.io
<!DOCTYPE html>
<html>
<head>
<style> 
.flex-container {
    display: -webkit-flex;
    display: flex;  
    -webkit-flex-flow: row wrap;
    flex-flow: row wrap;
    text-align: center;
}

.flex-container > * {
    padding: 15px;
    -webkit-flex: 1 100%;
    flex: 1 100%;
}

.article {
    text-align: left;
}

header {background: purple;color:black;}
footer {background: #aaa;color:white;}
.nav {background:#eee;}

.nav ul {
    list-style-type: none;
    padding: 0;
}
.nav ul a {
    text-decoration: none;
}

@media all and (min-width: 768px) {
    .nav {text-align:center;-webkit-flex: 1 auto;flex:1 auto;-webkit-order:1;order:1;}
    .article {-webkit-flex:5 0px;flex:5 0px;-webkit-order:2;order:2;}
    footer {-webkit-order:3;order:3;}
}
</style>
</head>
<body>

<div class="flex-container">
<header>
  <h1>The S&M Wedding</h1>
</header>

<nav class="nav">
<ul>
  <li><a href="index.html">Home</a></li>
  <li><a href="about_us.html">About Us</a></li>
  <li><a href="location_and_site_map.html">Wedding and Reception Location</a></li>
  <li><a href="security_plan_outline.html">Security Plan Outline</a></li>
  <li><a href="links.html">Links</a></li>
</ul>
</nav>

<article class="article">
  <h1>Hello and Welcome to Mark and Laura's Wedding Website!</h1>
  <img src="cover_photo.jpg" alt="Logo"
  style="width:500px;height:600px;">
  <p><strong></strong></p>
</article>

<footer>Copyright &copy; MarkDesign.com 
<p>Any problems with the website please email support@thesandmwedding.com</p></footer>
</div>

</body>
</html>

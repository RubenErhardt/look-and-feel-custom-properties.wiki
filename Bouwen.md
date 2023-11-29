Na de analyse ben ik dit gaan bouwen. 
Ik heb eerst de HTML geschreven:
```HTML
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>b-raincontactartikel</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
     <div class="article-container">
     <section class="article-box1">
        <div class="article-details1">
           <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/51/Facebook_f_logo_%282019%29.svg/1200px-Facebook_f_logo_%282019%29.svg.png"alt="Bedrijf 3 Afbeelding" class=" article-img1">
           <h2>"Facebook"</h2>
           <p>b-RAIN is een fantastische app!</p>
           <div class="rating-star"> ★★★☆☆</div>
        </div>
     </section>
     <section class="article-box2">
        <div class="article-details2">
           <img src="https://storage.googleapis.com/support-kms-prod/ZAl1gIwyUsvfwxoW9ns47iJFioHXODBbIkrK"
              alt="Bedrijf 3 Afbeelding" class=" article-img2">
           <h2>"Google"</h2>
           <p>b-RAIN is een fantastische app! </p>
           <div class="rating-star">
              ★★★☆☆
           </div>
        </div>
     </section>
     <section class="article-box3">
        <div class="article-details3">
           <img src="https://www.thebusinesstoolkit.com/wp-content/uploads/2023/07/x-tweet.jpeg"
              alt="Bedrijf 3 Afbeelding" class=" article-img3">
           <h2>"Twitter"</h2>
           <p>b-RAIN is een fantastische app! </p>
           <div class="rating-star">
              ★★★☆☆
           </div>
        </div>
     </section>
</body>
</html>
```

Toen heb ik de CSS geschreven, hierbij heb ik gebruik gemaakt van de root die ik heb gemaakt bij analyseren. Door de custom properties is mijn code consistent.Hierdoor is elk "article" exact hetzelfde. Ook heb ik een duidelijke structuur in mijn css gemaakt. Ik heb uitgelegd wat alles betekend.
```CSS
--primary-color:white; /* achtergrond kleur */
--secondary-color:blue;/* kleur artikel*/
--tertiary-color:rgb(255, 2, 175); /* tekst*/
--primary-font:"Gill Sans", sans-serif;
--secondary-font:"cursive";
--article-height:450px; /* hoogte artikel*/
--img-height:250px; /* hoogte afbeelding*/
--img-width:250px; /* breedte afbeelding*/
--box-margin:10px; /*the space around an element's border*/
--box-padding:10px; /*the space between its content and its border*/
--img-margin:15px;
--img-border-radius:20px; /*rounds the corners of an element's outer border edge*/
--transform-article:translateY(20px); /*animatie artikel*/

}

body {
    font-family: var(--primary-font);
    margin: 0;
    padding: 0;
    background-color:var(--primary-color);
    
}

.article-container {
    display:flex;
    padding: 10px;
}
  
**/* hele kaartje*/**
.article-box1,.article-box2,.article-box3 {
    height: var(--article-height);
    background-color: var(--secondary-color);
    box-shadow: 0 2px 5px var(--tertiary-color);
    margin: 10px;
    padding: 10px;
    border-radius: 10px;
}
**/* afbeelding kaartje*/**
.article-img1,.article-img2,.article-img3{
    width: var(--img-width);
    height: var(--img-height);
    border-radius:var(--img-border-radius);
    margin-bottom: var(--img-margin);
}
**/* plaatsing kaartje*/**
.article-details1,.article-details2,.article-details3 {
    text-align: center;
}
**/* welk bedrijf review*/**
.article-details1 h2,.article-details2 h2,.article-details3 h2 {
    color: var(--tertiary-color);
    margin-bottom: 15px;
}
**/* wat het bedrijf zegt*/**
.article-details1 p,.article-details2 p,.article-details3 p{
    color: var(--tertiary-color);
}

.rating-star {
    color: #ff9d00;
    font-size: 24px;
    margin-top: 10px;
}

**/* effect*/**
.article-box1:hover,.article-box2:hover,.article-box3:hover{
    transform: var(--transform-artikel);
    transition: opacity 0.5s ease-in-out, transform 0.5s ease-in-out;
}
```

deze link gaat naar de website: https://rubenerhardt.github.io/look-and-feel-custom-properties/

```html
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Extrait Littéraire - Le Petit Prince</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    font-family: 'Segoe UI', sans-serif;
    background: linear-gradient(rgba(0,0,0,0.65),
    rgba(0,0,0,0.65)),
    url('https://images.unsplash.com/photo-1506744038136-46273834b3fb');
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
    color: white;
}

header{
    background: rgba(0,0,0,0.7);
    padding: 20px;
    position: sticky;
    top: 0;
}

nav{
    display:flex;
    justify-content:space-between;
    align-items:center;
}

.logo{
    font-size:24px;
    font-weight:bold;
    color:#ffd700;
}

nav ul{
    display:flex;
    list-style:none;
}

nav ul li{
    margin-left:20px;
}

nav ul li a{
    text-decoration:none;
    color:white;
    transition:0.3s;
}

nav ul li a:hover{
    color:#ffd700;
}

.hero{
    text-align:center;
    padding:100px 20px;
    animation:fadeIn 2s ease;
}

.hero h1{
    font-size:50px;
    margin-bottom:15px;
}

.hero p{
    font-size:20px;
}

main{
    max-width:900px;
    margin:auto;
    padding:40px 20px;
}

article{
    background:rgba(255,255,255,0.12);
    backdrop-filter: blur(8px);
    padding:30px;
    border-radius:15px;
    animation:slideUp 1.5s ease;
}

article h2{
    color:#ffd700;
    margin-bottom:15px;
}

blockquote{
    border-left:5px solid #ffd700;
    padding-left:20px;
    margin:20px 0;
    font-style:italic;
    font-size:22px;
}

section{
    margin-top:20px;
}

footer{
    text-align:center;
    background:rgba(0,0,0,0.8);
    padding:20px;
    margin-top:40px;
}

@keyframes fadeIn{
    from{
        opacity:0;
    }
    to{
        opacity:1;
    }
}

@keyframes slideUp{
    from{
        transform:translateY(50px);
        opacity:0;
    }
    to{
        transform:translateY(0);
        opacity:1;
    }
}
</style>

</head>
<body>

<header>
<nav>
<div class="logo">📚 Littérature</div>

<ul>
<li><a href="#accueil">Accueil</a></li>
<li><a href="#extrait">Extrait</a></li>
<li><a href="#auteur">Auteur</a></li>
</ul>
</nav>
</header>

<section class="hero" id="accueil">
<h1>Le Petit Prince</h1>
<p>Un chef-d'œuvre d'Antoine de Saint-Exupéry</p>
</section>

<main>

<article id="extrait">

<h2>Extrait Littéraire</h2>

<blockquote>
« On ne voit bien qu'avec le cœur.
L'essentiel est invisible pour les yeux. »
</blockquote>

<section>
<p>
Cette célèbre citation extraite du roman
<em>Le Petit Prince</em> nous enseigne que
les valeurs humaines telles que l'amitié,
l'amour et la confiance sont plus importantes
que les apparences matérielles.
</p>
</section>

<section id="auteur">
<h2>À propos de l'auteur</h2>

<p>
Antoine de Saint-Exupéry est un écrivain,
poète et aviateur français né en 1900.
Son œuvre la plus connue, <em>Le Petit Prince</em>,
est traduite dans des centaines de langues
et demeure l'un des livres les plus lus au monde.
</p>

</section>

</article>

</main>

<footer>
<p>
TP de Système d'Information et de Communication © 2026
</p>
</footer>

</body>
</html>
```

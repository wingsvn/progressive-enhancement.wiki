# mobile menu component & core functionality
core functionality: het kunnen navigeren van de ene naar de andere pagina binnen een website.

# laag 1: ontwerpen & html

<img width="946" alt="image" src="https://github.com/wingsvn/progressive-enhancement/assets/144009709/6ec6f557-cd9a-4d7b-8b68-a4e1e77f22bb">

Ik heb in html een werkende website opgezet zonder styling met een link: "menu" die naar het menu gaat.

```html

<a href="#menu">Menu</a>

<nav id="menu">
  <ul>
    <li>
    </li>
  </ul>
</nav>
```

<img width="461" alt="image" src="https://github.com/wingsvn/progressive-enhancement/assets/144009709/1b64131d-d61a-454e-a37b-060907bb7e61">


# laag 2: basic css styling

Vervolgens heb ik de layout van de navigatie aangepast.

``` css
body {
   margin: 0;
   padding: 0;
}

main a {
   background-color: var(--blue);
   color: var(--green);
   text-decoration: none;
   border-radius: 0.3rem;
   padding: 0.3rem;
}

nav {
   background-color: var(--green);
   height: 100vh;
   width: 75vw;
}

nav ul {
   list-style: none;
   margin: 0;
   padding: 0;
   padding-top: 5rem;
}

nav ul li {
   cursor: pointer;
   display: block; /* het vullen van de hele list item, zo is de hele list item klikbaar en niet alleen de <a>*/
}

nav ul li a {
   display: block; /* het vullen van de hele breedte van het <a> element */
   text-decoration: none;
   color: var(--blue);
   font-weight: 700;
   padding: 1rem;
}

nav ul li:hover {
   background-color: var(--blue);
}

nav ul li a:hover {
   color: var(--green);
}

nav a.close {
   position: absolute;
   right: 2rem;
   top: 2rem;
}

nav a.close:active {
   border: 0.1rem solid black;
   padding: 0.3rem;
   border-radius: 1.5rem;
}

nav ul li:focus, nav ul li a:focus {
   color: var(--green);
   background-color: var(--blue);
}
```

met ```:focus``` zorg ik dat er een duidelijke focus is tijdens het tabben voor keyboard gebruikers.

<img width="399" alt="image" src="https://github.com/wingsvn/progressive-enhancement/assets/144009709/028da0a4-1825-4d55-8f89-53be11616760">

# laag 3: progressive enhancements + evt. javascript

Met ```:target``` zorg ik voor het in- en uitklappen van het menu en voor een grijze filter waneer de nav "actief" is. Dit is een progressive enhancements omdat niet alle browsers transform ondersteunen. Mocht dit niet werken dan is het menu niet meer in- en uitklapbaar, maar krijg je het menu standaard bovenaan het scherm te zien.

``` css
nav {
  background-color: var(--green);
  height: 100vh;
  width: 50vw;
  transition: 0.5s ease-out;
  transform: translateX(-100%); /* verbergen van de nav */
  z-index: 100; /* overlay van de nav op de main */
  position: fixed;
  inset: 0;
  right: 100%;
}

/* interactie in- en -uitklappen van menu */

nav:target {
   transform: translateX(0);
}

nav:target + main {
   background: grey 80%;
}
```

<img width="533" alt="image" src="https://github.com/wingsvn/progressive-enhancement/assets/144009709/9aad6962-e523-43bb-925f-bfbf5300b275">


# testen

Ik heb de website getest op Chrome en Safari, deze werkt op alle 3 de lagen.
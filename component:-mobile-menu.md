# mobile menu component & core functionality

# laag 1: ontwerpen & html

Ik heb in html een werkende website opgezet zonder styling met een link die naar het menu gaat.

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
				position: relative;
			}

			nav ul {
				list-style: none;
				/* margin-top: 2rem; */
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
```
<img width="399" alt="image" src="https://github.com/wingsvn/progressive-enhancement/assets/144009709/028da0a4-1825-4d55-8f89-53be11616760">

# laag 3: progressive enhancements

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


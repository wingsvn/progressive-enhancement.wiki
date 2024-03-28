# carrousel component & core functionality
core functionality: het weergeven van items/foto's of andere content.

# laag 1: ontwerpen & html

Ik heb een schets gemaakt van de carrousel en een breakdown gemaakt met de html elementen.

<img width="588" alt="image" src="https://github.com/wingsvn/progressive-enhancement/assets/144009709/14ef1366-07e1-4211-80f4-0dd0c9df4487">

``` html

<section>
   <article>
      <blockquote>“Websites leren bouwen, én praktijkervaring opdoen?”</blockquote>
   </article>

   <article>
      <blockquote>“FDND is de enige HBO-opleiding voor Frontend Development in Nederland, in twee jaar stomen wij jou klaar voor het werkveld”</blockquote>
   </article>

   <article>
      <blockquote>“Je werkt bij ons aan échte projecten voor échte opdrachtgevers”</blockquote>
   </article>
</section>

<div class="carrousel-buttons">
   <button class="carrousel-button" id="prevButton">Vorige</button>
   <button class="carrousel-button" id="nextButton">Volgende</button>
</div>
```

# laag 2: basic css styling

Ik heb een scroll-functie toegevoegd zodat er horizontaal door de slides heen gescrolled kan worden door de gebruikers.

``` css
section {
   display: flex;
   overflow-x: scroll;
}

article {
   display: flex;
   align-items: center;
   font-size: 2em;
   font-weight: bold;
   background-color: var(--purple);
   height: 10em;
   text-align: center;
   width: 30em;
   flex: 30em 0 0; /* shorthand for flex-grow, flex-shrink and flex-basis */
}
```

```flex``` het artikel heeft een grote van 0 maar kan meegroeien tot 30em als daar ruimte voor is.

<img width="577" alt="image" src="https://github.com/wingsvn/progressive-enhancement/assets/144009709/39fadc4f-0ec8-4b93-bc62-8f30d391f53c">


# laag 3: progressive enhancements

```css
@supports (scroll-snap-type: x mandatory) {
   section {
      scroll-snap-type: x mandatory;
   }
}

article {
scroll-snap-align: center; /* "snap" naar het midden van het artikel bij scrollen */
}
```

Als enhancement heb ik hier de ```scroll-snap-type``` toegevoegd voor een "betere" scroll-functie.
Als 3e laag heb ik ook de buttons toegevoegd mbv van javascript als extra optie om door de carrousel heen te klikken.

stap 1: verwijzen naar/selecteer de elementen waarop de interactie zal plaatsvinden.

```js 
const prevButton = document.getElementById('prevButton');
const nextButton = document.getElementById('nextButton');
const section = document.querySelector('section');
```

stap 2: met ```addEventlistener``` de actie toevoegen aan de buttons.

```js
prevButton.addEventListener('click', () => {
   section.scrollBy({
   left: -section.offsetWidth, // horizontaal scrollen naar het vorige item
   behavior: 'smooth' // smooth scrolling effect
   });
});

nextButton.addEventListener('click', () => {
   section.scrollBy({
   left: section.offsetWidth, // horizontaal scrollen naar het volgende item
   behavior: 'smooth' // smooth scrolling effect
   });
});
```

```scrollBy``` functie om te scrollen door content.

```left``` zorgt voor het scrollen door carrousel op de x-as (horizontaal).

```-section``` negatieve waarde, dus naar het vorige item.

```section``` positieve waarde, dus naar het volgende item


<img width="763" alt="image" src="https://github.com/wingsvn/progressive-enhancement/assets/144009709/08ee753f-4762-45f0-8b81-3870e05110f5">


# testen

Ik heb de website getest op verschillende browsers.

Op Chrome werkt hij op alle 3 de lagen goed.
<img width="895" alt="image" src="https://github.com/wingsvn/progressive-enhancement/assets/144009709/0da1e648-6236-4b76-b8ae-3feddfe54ef9">

Op Safari komt laag 2 wel door, maar laag 3 met de extra enhancements niet. De knoppen zie je dus niet terug in de carrousel.
<img width="938" alt="image" src="https://github.com/wingsvn/progressive-enhancement/assets/144009709/f0746da5-226c-49cf-a6fe-02f8caf9654e">


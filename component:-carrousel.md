# carrousel component & core functionality
basis functie: het weergeven van items/foto's of andere content.

# laag 1: ontwerpen & html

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

Ik heb een scroll-functie toegevoegd zodat er door de slides heen gescrolled kan worden door de gebruikers.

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

<img width="577" alt="image" src="https://github.com/wingsvn/progressive-enhancement/assets/144009709/39fadc4f-0ec8-4b93-bc62-8f30d391f53c">


# laag 3: progressive enhancements

```css
@supports (scroll-snap-type: x mandatory) {
   section {
      scroll-snap-type: x mandatory;
   }
}
```

Als enhancement heb ik hier de ```scroll-snap-type``` toegevoegd voor een "betere" scroll-functie.
Als 3e laag heb ik ook de buttons toegevoegd mbo van javascript als extra optie om door de carrousel heen te klikken.

```js 

const prevButton = document.getElementById('prevButton');
const nextButton = document.getElementById('nextButton');
const section = document.querySelector('section');

// Event listener for previous button
prevButton.addEventListener('click', () => {
   section.scrollBy({
   left: -section.offsetWidth, // Scroll to previous item
   behavior: 'smooth' // Smooth scrolling effect
   });
});

// Event listener for next button
nextButton.addEventListener('click', () => {
   section.scrollBy({
   left: section.offsetWidth, // Scroll to next item
   behavior: 'smooth' // Smooth scrolling effect
   });
});
```

<img width="763" alt="image" src="https://github.com/wingsvn/progressive-enhancement/assets/144009709/08ee753f-4762-45f0-8b81-3870e05110f5">


# testen

Ik heb de website getest op verschillende browsers.

Op Chrome werkt hij op alle 3 de lagen goed.
<img width="895" alt="image" src="https://github.com/wingsvn/progressive-enhancement/assets/144009709/0da1e648-6236-4b76-b8ae-3feddfe54ef9">

Op Safari komt laag 2 wel door, maar laag 3 met de extra enhancements niet. De knoppen zie je dus niet terug in de carrousel.
<img width="938" alt="image" src="https://github.com/wingsvn/progressive-enhancement/assets/144009709/f0746da5-226c-49cf-a6fe-02f8caf9654e">


# FAQ component & core functionaliteit
core functionality: meer informatie kunnen lezen over een bepaald onderwerp.

# laag 1: ontwerpen & html

Ik heb een schets gemaakt van het component en onderzocht welke HTML elementen hierbij horen. Dit heb ik verwerkt in de breakdown van de schets.

<img width="600" alt="image" src="https://github.com/wingsvn/progressive-enhancement/assets/144009709/1a97583e-772c-4396-b887-5ac43b5d1f70">


```html
<details>
   <summary> question? </summary>
   <p> answer. </p>
</details>
```

```details``` een element dat wordt gebruikt om details van een sectie te weergeven, maar die bij default verborgen zijn.

<img width="713" alt="image" src="https://github.com/wingsvn/progressive-enhancement/assets/144009709/c07ecd80-6b4b-4426-b491-f4cc5bfe6e09">

# laag 2: basic css styling

Ik heb vervolgens voor de basic layout verzorgd met css.


```css
details {
   margin: 1em;
   cursor: pointer;
}

summary {
   padding: 1em;
   width: fit-content;
   border: 0.1em solid black;
   border-radius: 0.5em;
}

p {
   margin-left: 1em;
   padding: 1em;
}
```

<img width="476" alt="image" src="https://github.com/wingsvn/progressive-enhancement/assets/144009709/a19263b5-3630-46f1-a668-32f6e617639f">

# laag 3: progressive enhancements

Vervolgens heb ik gekeken naar de extra styling, dus in dit geval verandering van kleur als er op zo een ```<details>``` element wordt geklikt. Mocht op sommige browser ```nth-of-type()``` niet werken, dan hebben ze nog de basic css styling laag 2. 

```nth-of-type()``` hiermee kan ik het 2e en 3e element een andere kleur geven.

met het ```open``` attribute heb ik andere styling meegegeven aan het ```details``` element.

```css
/* kleur + border change */  

details[open] summary {
   background-color: var(--purple);
   border-radius: 0.5em 0.5em 0 0;
   border: none;
}

details[open] p {
   background-color: var(--purple);
   border-radius: 0 0.5em 0.5em 0.5em;
   margin: 0;
}

details:nth-of-type(2)[open] summary {
   background-color: var(--yellow);
   border-radius: 0.5em 0.5em 0 0;
   border: none;
}

details:nth-of-type(2)[open] p {
   background-color: var(--yellow);
   border-radius: 0 0.5em 0.5em 0.5em;
   margin: 0;
}
```

Er worden standaard driehoek icoontjes meegegeven als list-style op ```><details>``` deze heb ik weggehaald en veranderd naar "x" en "+".

```::before``` pseudo-element waarmee ik extra inhoud voor een element kan toevoegen.

```css
/* progressive enhancement: andere 'icoontjes' */
details summary {
   list-style: none;
}

details[open] summary::before {
  content: "x ";
} 

details:not([open]) summary::before {
  content: "+ ";
} 
```

<img width="614" alt="image" src="https://github.com/wingsvn/progressive-enhancement/assets/144009709/3b4e86e0-1766-479c-886d-a7c697748377">


# testen

Ik heb de website getest op verschillende browsers.

<img width="660" alt="image" src="https://github.com/wingsvn/progressive-enhancement/assets/144009709/cff70360-01ee-4520-8f3c-dda418dc3bdd">


Op Chrome werkt de website naar behoren. Op Safari ziet-ie er net iets anders uit.

<img width="757" alt="image" src="https://github.com/wingsvn/progressive-enhancement/assets/144009709/38cdf0be-5426-4496-887e-63eff55bd524">



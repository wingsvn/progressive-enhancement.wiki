Welcome to the progressive-enhancement wiki!

# component: carrousel

html 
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

			<article>
				<blockquote>“In het studiomodel werken studenten onder begeleiding van coaches en experts uit het vakgebied aan praktijkgerichte opdrachten”</blockquote>
			</article>

			<article>
				<blockquote>“Bij FDND leer je websites bouwen en andere belangrijke skills die jij in de praktijk toe kan passen”</blockquote>
			</article>
		
			<article>
				<blockquote>“Een Associate degree-opleiding is een tweejarige hbo-opleiding op niveau 5”</blockquote>
			</article>
		</section>

basic css
section {
				display: flex;
		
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
				flex: 30em 0 0;
				padding: 1em;
			}

	

			article:nth-of-type(2n) {
				background-color: var(--yellow);
			}

			article:nth-of-type(3n) {
				background-color: var(--green)
			}

```

<img width="718" alt="image" src="https://github.com/wingsvn/progressive-enhancement/assets/144009709/4bd0fd55-1050-4b65-8c79-bfcd252dc66e">


# component: faq

core html
```html
<details>
			<summary>Wat is frontend development?</summary>
			<p>Een frontend developer ontwerpt en bouwt websites in HTML, CSS en JavaScript. Deze frontend talen leer je bij ons, je hebt dus geen voorkennis nodig.</p>
		</details>
		
		<details>
			<summary>Moet ik al kunnen coderen?</summary>
			<p>Nee, je hebt helemaal geen voorkennis nodig om te beginnen aan deze opleiding, we kunnen je alles leren! Als je wel al voorkennis hebt, is dat alleen maar goed, dan kunnen we je helpen je skills te verbeteren en te verdiepen in de stof.</p>
		</details>
		
		<details>
			<summary>Wat is een Associate Degree?</summary>
			<p>Een Associate degree-opleiding is een tweejarige hbo-opleiding op niveau 5. Een Ad slaat een brug tussen het mbo-4 (niveau 4) en een hbo-bachelor (niveau 6). Met een Associate degree kies je voor een praktijkgerichte hbo-opleiding; je wordt opgeleid voor een beroep dat aansluit bij de praktijk. In dit geval word je opgeleid tot ‘frontend designer/developer' of kortweg ‘frontender’. Frontenders ontwerpen en maken interactieve, toegankelijke toepassingen voor het web. Frontenders werken binnen het gebied van software development, interactieontwerp en digitaal visueel ontwerp.
				Na afronding van deze tweejarige hbo-opleiding, krijg je een wettelijk erkend hbo-diploma met de graad Associate degree. Met dit Ad-diploma kun je direct aan de slag in het werkveld of doorstromen naar de bacheloropleiding Communication and Multimedia Design (CMD).</p>
		</details>
```

<img width="713" alt="image" src="https://github.com/wingsvn/progressive-enhancement/assets/144009709/c07ecd80-6b4b-4426-b491-f4cc5bfe6e09">


css

``` css
details {
				text-align: left;
				margin: 1em;
				border: 0.1em solid black;
				border-radius: 0.5em;
				inline-size: max-content;
				cursor: pointer;
			}

			summary {
				padding: 1em;
			}

			p {
				margin-left: 1em;
			}
```

progressive enhancements in css toevoegen

```css
details[open] {
				background-color: var(--purple);
				border: none
			}

			details:nth-of-type(2)[open] {
				background-color: var(--green);
				border: none;
			}

			details:nth-of-type(3)[open] {
				background-color: var(--yellow);
				border: none;
			}
```
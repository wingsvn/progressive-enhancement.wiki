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

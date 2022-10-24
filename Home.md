<h2>Lighthouse check</h2>

![accessibility](https://user-images.githubusercontent.com/112855711/197495027-8976b666-f590-4962-97e4-538f5a2e3048.png)


<h3>Problemen:</h3>

<ul>

<li>Aria attributes do not match their roles</li>
<p><br></p>

<li>Buttons do not have an accessible name</li>
<p>-screen-readers lezen nu "button", hierdoor weet de persoon niet waar een button naar toeverwijst.<br>-Je kunt dit oplossen door in de button alt="" en daar in te zetten waar de knop voor is.</p>

<li>Img elements do not have alt atributes</li>
<p>-screen-readers lezen nu hoe een foto is opgeslagen, ipv een alternative text.<br>
-Dit is optelossen door bij img alt="" toe te voegen en daar een beschrijfing van de foto in te zetten.</p>

<li>Links do not have a discernible name</li>
<p>-Als je een screen-reader gebruikt weet je niet waar een link je naar toe brengt.<br>-Dit is op te lossen door een goede link text te schrijven.</p>

<li>Background and foreground colors do not have a sufficient contrast ratio.</li>
<p>-Er zit niet genoeg contrast tussen de kleuren waardoor text slecht leesbaar word.<br>-Je kan de kleuren aanpassen.</p>



<h3>Goede dingen:</h3>

<li>[aria-hidden="true"] is not present on the document <body></li>
<p>-Screen-readers kunnen hierdoor elementen niet meer zien.</p>

<li>[aria-*] attributes have valid values</li>
<p>De variable zijn goed gespeld en kloppen.</p>

<li>[aria-*] attributes are valid and not misspelled</li>
<p>-De attributen zijn goed gespeld en kloppen.</p>

<li>[aria-*] ARIA IDs are unique</li>
<p>-Alle ids zijn uniek, hierdoor wordt niks overgeslagen.</p>

<li>[user-scalable="no"] is not used in the <meta name="viewport"> element and the [maximum-scale] attribute is not less than 5.</li>
<p>-Inzoomen is niet uitgeschakeld, dit is fijn voor mensen die slecht zicht hebben.</p>

<li>[aria-hidden="true"] elements do not contain focusable descendents</li>
<p>-Er zijn geen elementen die je nodig hebt voor de site binnen een element dat de screen-reader niet kan zien.</p>

<li>The page contains a heading, skip link, or landmark region</li>
<p>-Je kan naar een volgend deel van de site skippen met het toetsenbord zodat je niet steeds hetzelfde hoort.</p>

<li>Document has a <title> element</li>
<p>-De titel van de pagina is belangrijk want dan weet de gebruiker al een beetje wat er voor zich staat en het zorgt ervoor dat je site makelijker te vinden is voor google.</p>

<li>[id] attributes on active, focusable elements are unique</li>
<p>-Als je op een element staat zit de focus alleen op dat element en nergens anders.</p>

<li><html> element has a [lang] attribute</li>
<p>-De screen-reader weet nu dat de taal nederlands is, anders pakt de screen-reader de standaard taal die de gebruiker heeft ingesteld.</p>

<li><html> element has a valid value for its [lang] attribute</li>
<p>-De variabele klopt en is juist gespeld.</p>

<li>Lists contain only <li> elements and script supporting elements (<script> and <template>).</li>
<p>-De lijst is op de juiste manier gemaakt zodat screen-readers het goed voorlezen.</p>

<li>List items (<li>) are contained within <ul> or <ol> parent elements</li>
<p>-De lijst items zitten in een lijst element waardoor een screen-reader weet dat het om een lijst gaat.</p>

<li>No element has a [tabindex] value greater than 0</li>
<p>-Dit zorgt ervoor dat de navigatie door middel van tab goed gaat.</p>

<li>Heading elements appear in a sequentially-descending order</li>
<p>-De grootte gaat een een ordelijke manier dit maakt het makelijker om de pagina te navigeren en te begrijpen.</p>



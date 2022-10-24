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
<p><br></p>

<li>[aria-*] attributes have valid values</li>
<p><br></p>

<li>[aria-*] attributes are valid and not misspelled</li>
<p><br></p>

<li>[aria-*] ARIA IDs are unique</li>
<p><br></p>

<li>[user-scalable="no"] is not used in the <meta name="viewport"> element and the [maximum-scale] attribute is not less than 5.</li>
<p><br></p>

<li>[aria-hidden="true"] elements do not contain focusable descendents</li>
<p><br></p>

<li>The page contains a heading, skip link, or landmark region</li>
<p><br></p>

<li>Document has a <title> element</li>
<p><br></p>

<li>[id] attributes on active, focusable elements are unique</li>
<p><br></p>

<li><html> element has a [lang] attribute</li>
<p><br></p>

<li><html> element has a valid value for its [lang] attribute</li>
<p><br></p>

<li>Lists contain only <li> elements and script supporting elements (<script> and <template>).</li>
<p><br></p>

<li>List items (<li>) are contained within <ul> or <ol> parent elements</li>
<p><br></p>

<li>No element has a [tabindex] value greater than 0</li>
<p><br></p>

<li>Heading elements appear in a sequentially-descending order</li>
<p><br></p>

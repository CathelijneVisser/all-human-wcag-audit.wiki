![accessibility](https://user-images.githubusercontent.com/112855711/197487290-1703d435-0e2d-4071-bafb-c0f139d5f4ea.png)

<h3>Problemen:</h3>

<ul>
<li>Aria attributes do not match their roles</li>
<li>Buttons do not have an accessible name</li>
<li>Img elements do not have alt atributes</li>
<p>-screen-readers lezen nu hoe een foto is opgeslagen, ipv een alternative text.<br><br>
-Dit is optelossen door bij img alt="" toe te voegen en daar een beschrijfing van de foto in te zetten.</p>
<li>Links do not have a discernible name</li>
<li>Background and foreground colors do not have a sufficient contrast ratio.</li>
<li>Heading elements are not in a sequentially-descending order</li>


<h3>Goede dingen:</h3>
<li>[aria-hidden="true"] is not present on the document <body></li>
<li>[aria-*] attributes have valid values</li>
<li>[aria-*] attributes are valid and not misspelled</li>
<li>[user-scalable="no"] is not used in the <meta name="viewport"> element and the [maximum-scale] attribute is not less than 5.</li>
<li>[aria-hidden="true"] elements do not contain focusable descendents</li>
<li>The page contains a heading, skip link, or landmark region</li>
<li>Document has a <title> element</li>
<li>[id] attributes on active, focusable elements are unique</li>
<li><html> element has a [lang] attribute</li>
<li><html> element has a valid value for its [lang] attribute</li>
<li>Lists contain only <li> elements and script supporting elements (<script> and <template>).</li>
<li>No element has a [tabindex] value greater than 0
A value greater than 0 implies an explicit navigation ordering. Although technically valid, this often creates frustrating experiences for users who rely on assistive technologies. [Learn more](https://web.dev/tabindex/?utm_source=lighthouse&utm_medium=devtools).</li>

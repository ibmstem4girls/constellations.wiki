# CSS Elements
CSS (or **C**ascading **S**tyle **S**heets) control the styling on a webpage using specific properties, such as font color, font size, borders, text alignment, etc. You can do this inline in the HTML or in a separate .css file.

Examples of CSS properties:<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;```color```<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;```background-color```<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;```font-size```<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;```font-weight```<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;```text-align```<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;```border```<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;```padding```<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;```margin```<br />

<br /><br />
**What does CSS look like?**<br />
**Example 1**<br />
The following CSS alters a page to use purple text on a yellow background for h1 tags.<br />
In the CSS file:<br />
```
h1 {
background-color: yellow; color: purple;
font-weight: bold;
}
```

In the HTML file:<br />
```
<h1>Felise’s Awesome Webpage!</h1>
```
<img src="https://github.com/ibmstem4girls/constellations/blob/master/wiki-files/cssfmt.png" width="513">

<br /><br />
**Example 2**<br />
The following CSS alters a page to change the page background to yellow.<br />
In the CSS file:<br />
```
body {
background-color: yellow;
 }
```
<img src="https://github.com/ibmstem4girls/constellations/blob/master/wiki-files/cssfmt2.png" width="300">

<br /><br />
**Example 3**<br />
The following CSS alters the page to add a border to the elements in \<p\> tags.<br />
In the CSS file:<br />
```
p {
border-style: solid;
 }
```
<img src="https://github.com/ibmstem4girls/constellations/blob/master/wiki-files/cssfmt3.png" width="300">

<br /><br />
**Example 4**<br />
The following CSS alters the page to use red text in \<p\> tags.<br />
In the CSS file:<br />
```
p {
color:red; 
 }
```
<img src="https://github.com/ibmstem4girls/constellations/blob/master/wiki-files/cssfmt4.png" width="300">

<br /> <br />
**Example 5**<br />
The following CSS alters the page to use red text with size 40 font in \<p\> tags.<br />
In the CSS file:<br />
```
p {
color:red;
 font-size: 40px;
 }
```
<img src="https://github.com/ibmstem4girls/constellations/blob/master/wiki-files/cssfmt5.png" width="300">

<br /><br />
**Putting it all together:**<br />
In the HTML file:<br />
<img src="https://github.com/ibmstem4girls/constellations/blob/master/wiki-files/cssexample1.png"><br />
In the CSS file:<br />
<img src="https://github.com/ibmstem4girls/constellations/blob/master/wiki-files/cssexample2.png"><br />
The result:<br />
<img src="https://github.com/ibmstem4girls/constellations/blob/master/wiki-files/cssexample3.png">

<br /><br />
To learn more about CSS, check out [https://www.w3schools.com/cssref/default.asp](https://www.w3schools.com/cssref/default.asp).

# JavaScript Elements
JavaScript is a widely used programming language, which adds functionality and interaction to web pages. Any web page you see today most likely uses JavaScript. This is the brain of our webpage!

We are going to store information about a star by saving in key/value pairs in the JavaScript (the brain!):<br />
<img src="https://github.com/ibmstem4girls/constellations/blob/master/wiki-files/kvpair.png" width="315">

We can separate different key/value pairs with a comma:<br />
<img src="https://github.com/ibmstem4girls/constellations/blob/master/wiki-files/kvpair2.png" width="150">

We can group the data using curly brackets {}:<br />
<img src="https://github.com/ibmstem4girls/constellations/blob/master/wiki-files/kvpair3.png" width="170">

To group a series of stars together, we can use square brackets []:<br />
<img src="https://github.com/ibmstem4girls/constellations/blob/master/wiki-files/kvpair4.png" width="180">

We can also nest these key/value pairs in a bigger key/value pair:<br />
<img src="https://github.com/ibmstem4girls/constellations/blob/master/wiki-files/kvpair5.png" width="500">

<br /><br />
See the **Generate JSON data for your constellation** section on [https://github.com/ibmstem4girls/constellations/wiki/Step-6.-Activity-Instructions](https://github.com/ibmstem4girls/constellations/wiki/Step-6.-Activity-Instructions) to learn how to use the JSON generator to create your stars.
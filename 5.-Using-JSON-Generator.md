# Generate JSON data
To generate JSON data for your constellation:<br />
1. Navigate into folder called “json-generator”.
2. Double click on **json-generator.html** to open in the browser.
3. Choose the constellation name and enter the (x,y) coordinates for
your **first star**, the colour, and the number of spikes.
4. Click on “Add Star”.
5. Repeat step 3-4 until all stars are added.

<p></p>
You should see something like this in the box below. Notice that as you add more stars, you have one “info chunk” for each star, grouped in {}.<br />
<img src="https://github.com/ibmstem4girls/constellations/blob/master/wiki-files/jsonexample.png" width="864">

# Fix any mistakes
If you make a mistake, you can delete the star.<br />
1. Find the Star ID to delete from the code:<br />
<img src="https://github.com/ibmstem4girls/constellations/blob/master/wiki-files/mistake1.png" width="358"><br />
2. Copy the ID name into top right box and press “Delete Star”:<br />
<img src="https://github.com/ibmstem4girls/constellations/blob/master/wiki-files/mistake2.png" width="543"><br />

# Add the JSON code to the JavaScript of the page
1. Navigate into the “scripts” folder.
2. Right click on “stars.js” and open in the **Sublime** editor.
3. Remove the old code in **stars.js**.
4. Copy and paste the text from the black code box in the json-generator into **stars.js**.
5. Save the file.
6. Open **docs/index.html** to see your constellation!
# 1. Edit the HTML to update the page
## Open index.html
Open the **index.html** file in two ways: one using the Sublime editor, and
one using a web browser.

**Mac users:**
1. Right-click the **index.html** file and select **Open with > Sublime Text.app**.
2. Right-click the file again and select **Open with > Firefox (or Internet Explorer)**.

**PC users:**
1. Right-click the **index.html** file and select **Open with Sublime Text**.
2. Right-click the file again and select **Open with Firefox (or Internet Explorer)**.

## Update the page information
Return to the **index.html** file in **Sublime**.<br />
1. Find the \<h1\> tag in the \<body\> section.
2. Delete the text “Your constellation name goes here!”.
3. Add the name of your constellation between the \<h1\> and \</h1\> tags.
4. Save the file.
5. Right click anywhere in the file and click “Open in browser” to open it in a
browser. Ensure your changes are there.

# 2. Edit the CSS to update the styles of the page
1. Open the **main.css** file in the **Sublime** text editor. 
2. Change the colour of the text in the \<h1\> tag.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_**TIP:** Choose a common colour, such as pink or blue, and then try one less common, such as lilac._
3. Save the **main.css** file and refresh your browser to view your changes.

# 3. Edit the JavaScript elements to update the functionality of the page
## Generate JSON data for your constellation
1. Navigate into folder called “json-generator”.
2. Double click on **json-generator.html** to open in the browser.
3. Choose the constellation name and enter the (x,y) coordinates for
your **first star**, the colour, and the number of spikes.
4. Click on “Add Star”.
5. Repeat step 3-4 until all stars are added.

<br /><br />
You should see something like this in the box below. Notice that as you add more stars, you have one “info chunk” for each star, grouped in **\{\}**.<br />
<img src="https://github.com/ibmstem4girls/constellations/blob/master/wiki-files/jsonexample.png" width="864">

## Fix any mistakes
If you make a mistake, you can delete the star.<br />
1. Find the Star ID to delete from the code:<br />
<img src="https://github.com/ibmstem4girls/constellations/blob/master/wiki-files/mistake1.png" width="358"><br />
2. Copy the ID name into top right box and press “Delete Star”:<br />
<img src="https://github.com/ibmstem4girls/constellations/blob/master/wiki-files/mistake2.png" width="543"><br />

## Add the JSON code to the JavaScript of the page
1. Navigate into the “scripts” folder.
2. Right click on “stars.js” and open in the **Sublime** editor.
3. Remove the old code in **stars.js**.
4. Copy and paste the text from the black code box in the json-generator into **stars.js**.
5. Save the file.
6. Open **index.html** to see your constellation!
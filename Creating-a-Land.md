# Creating your own land<br>
**land creation requires the knowledge of JSON**<br>
**if something is done wrong,  WebLander WILL crash (im to lazy to implement error detection T_T)<br>**
<br>
<br>
to make your land, start by making a folder in the Lands directory,<br>
name this the address your land will be accessable by. (use only caps, and replace spaces with dashes)<br>
<br>
inside of your land folder, add a file called 'main.json', this will be your lands data<br>
<br>
the content of main.json is split into 2 parts:<br>
* landdata (object)<br>
* elements (table)<br>
<br>
## Landdata <br>
landdata is where the land data is stored (duh....)<br>
landdata currently has 4 components:<br>
* name - The windows name (string)<br>
* back - The background color (formatted like: ["Color",R value,G value,B value])<br>
* colr - The default text color (formatted like: ["Color",R value,G value,B value])<br>
* size - The default size of text (int)<br>
* font - The default font of text (string)<br>
data not specified will automaticly default<br>
<br><br>
## Elements<br>
Each element is its own object, with their own type deffinition (string)<br>
* text - text........ what else do you want me to say?<br>
(yea text is the only one for now, ill add more when the freespace update comes out)<br>
<br>
## Text<br>
* text - The text...... (string)<br>
* size - The size of the text (int)<br>
* colr - The text color (formatted like: ["Color",R value,G value,B value])<br>
* font - The font of the text (string)<br>
<br>
uhm... thats it really?<br>
if you need any more formatting help, look at the home pages format code :P<br>


The following examples illustrate the basic text styles:

<table>
	<tr>
		<td style="width:25%;"><b>Text style</b></td>
		<td style="width:25%;"><b>HTML code</b></td>
		<td style="width:25%;"><b>Markdown code</b></td>
		<td style="width:25%;"><b>Result</b></td>
	</tr>
	<tr>
		<td>Bold text</td>
		<td>`<strong>Bold text</strong>`</td>
		<td>`**Bold text**`</td>
		<td><strong>Bold text</strong></td>
	</tr>
		<tr>
		<td>Italic text</td>
		<td>`<i>Italic text</i>`</td>
		<td>`*Italic text*`</td>
		<td><i> Italic text </i> </td>
	</tr>
	<tr>
		<td>Colored text</td>
		<td>`<font style="color: #3399FF">Text with colors</font>`</td>
		<td>Not supported</td>
		<td><font style="color: #3399FF">Text with colors</font></td>
	</tr>
		<tr>
		<td>Line break</td>
		<td>`Text with <br> line break`</td>
		<td>Not supported</td>
		<td>Text with <br> line break </td>
	</tr>
		<tr>
		<td>One line space between paragraphs</td>
		<td>`Text with <br><br> one line space`</td>
		<td>Not supported</td>
		<td>Text with <br><br> one line space</td>
	</tr>
		<tr>
		<td>Code font, used to emphasize text such as attribute values or a single line of code</td>
		<td>`<code>text</code>`</td>
		<td><code>\`text\`</code></td>
		<td>`text`</td>
	</tr>
</table>

HTML and Markdown languages allow you to use unordered, or bulleted lists, and ordered, or numbered lists. You can even mix the two together.

### Ordered lists

<table>
<tr>
<td><b>HTML code</b></td>
<td><b>Markdown code</b></td>
<td><b>Result</b></td>
</tr>
<tr style="vertical-align:top;">
<td style="vertical-align:top;">

<pre><code>
<ol>
<li>Han Solo</li>
<li>Darth Vader</li>
<li>Boba Fett</li>
<li>Chewbacca</li>
<li>Master Yoda</li>
<li>Princess Leia</li>
</ol>
</code></pre>

</td>
<td style="vertical-align:top;">

<pre><code>
1. Han Solo
2. Darth Vader
3. Boba Fett
5. Chewbacca
8. Master Yoda
1. Princess Leia
</code></pre>

</td>
<td style="vertical-align:top;">
<ol>
<li>Han Solo</li>
<li>Darth Vader</li>
<li>Boba Fett</li>
<li>Chewbacca</li>
<li>Master Yoda</li>
<li>Princess Leia</li>
</ol>
</td>
</tr>
</table>

<div class="panel warning">
When you use Markdown to create an ordered (numbered) list, the output uses standard numbering beginning with `1.`, regardless of what numbers you use in the source code.  The list doesn't even need to start with `1.`, but this is not a good practice since it can be misleading for any editors of the page.
</div>

### Unordered lists

<table>
	<tr>
		<td><b>HTML code</b></td>
		<td><b>Markdown code</b></td>
		<td><b>Result</b></td>
	</tr>
	<tr style="vertical-align:top;">
		<td style="vertical-align:top;">

<pre><code>
<ul>
<li>Han Solo</li>
<li>Darth Vader</li>
<li>Boba Fett</li>
<li>Chewbacca</li>
<li>Master Yoda</li>
<li>Princess Leia</li>
</ul>
</code></pre>

		</td>
		<td style="vertical-align:top;">

<pre><code>
-  Han Solo
-  Darth Vader
+  Boba Fett
+  Chewbacca
-  Master Yoda
+  Princess Leia
</code></pre>

		</td>
		<td style="vertical-align:top;">
<t render="html.md">
-  Han Solo
-  Darth Vader
-  Boba Fett
-  Chewbacca
-  Master Yoda
-  Princess Leia
</t>
		</td>
	</tr>
</table>

<div class="panel note">
You can use hyphens (`-`), plus signs (`+`), or asterisks (`*`) to create a bulleted list in Markdown code, but it's not recommended to use them all in the same list. However, this feature can make the documentation more readable in some instances, as shown in the next example.
</div>

### Mixing ordered and unordered lists


<table>
	<tr>
		<td><b>HTML code</b></td>
		<td><b>Markdown code</b></td>
		<td><b>Result</b></td>
	</tr>
	<tr style="vertical-align:top;">
		<td style="vertical-align:top;">

<pre><code>
<ol>
<li>Jedi</li>
	<ul>
    <li>Master Yoda</li>
    <li>Luke Skywalker</li>
    <li>Obi-Wan Kenobi</li>
    </ul>
<li>Sith</li>
	<ul>
    <li>Darth Vader</li>
    <li>Emperor Palpatine</li>
    </ul>
<li>Mercenaries</li>
	<ul>
    <li>Rebel</li>
    	<ul>
        <li>Han Solo</li>
        <li>Chewbacca</li>
        </ul>
    <li>Empire</li>
    	<ul>
        <li>Boba Fett</li>
        </ul>
    </ul>
</ol>
</code></pre>

		</td>
		<td style="vertical-align:top;">

<pre><code>
1.  Jedi
	- Master Yoda
	- Luke Skywalker
	- Obi-Wan Kenobi
2.  Sith
	- Darth Vader
	- Emperor Palpatine
3.  Mercenaries
	- Rebel
		+ Han Solo
		+ Chewbacca
	- Empire
		+ Boba Fett
</code></pre>

		</td>
		<td style="vertical-align:top;">
<ol>
<li>Jedi</li>
	<ul>
    <li>Master Yoda</li>
    <li>Luke Skywalker</li>
    <li>Obi-Wan Kenobi</li>
    </ul>
<li>Sith</li>
	<ul>
    <li>Darth Vader</li>
    <li>Emperor Palpatine</li>
    </ul>
<li>Mercenaries</li>
	<ul>
    <li>Rebel</li>
    	<ul>
        <li>Han Solo</li>
        <li>Chewbacca</li>
        </ul>
    <li>Empire</li>
    	<ul>
        <li>Boba Fett</li>
        </ul>
    </ul>
</ol>
		</td>
	</tr>
</table>

To add a code snippet to the document, put it in a block between three back tick characters (<code>\`\`\`</code>) with information about the highlight type.

### Code example with a JSON object

This is an example of a code snippet highlighting a JSON object:

#### Code

<pre><code>
``` json
{
 "kind": "History",
 "name": "Thorgal"
}
```
</code></pre>

#### Result

``` json
{
"kind": "History",
"name": "Thorgal"
}
```

### Code example without highlighting

If you don't want to use highlighting, then insert `no-highlight` code as shown in this example:

#### Code

<pre><code>
``` no-highlight
{
 "kind": "History",
 "name": "Thorgal"
}
```
</code></pre>

#### Result

``` no-highlight
{
"kind": "History",
"name": "Thorgal"
}
```

<div class="panel info">
Java is obviously supported, but for the full list of highlighted supported languages, go to http://highlightjs.org/static/test.html.
</div>

You can use standard HTML formatting or Markdown (MD) to create tables. Tables are not part of MD itself, but GitHub Flavored Markdown (GFM) adds the table functionality.

### HTML tables
Create a table in HTML as shown in the following example:

**Code**

``` no-highlight
<table>
<tr>
  <th>One</th>
  <th>Two</th>
  <th>Three</th>
</tr>
<tr>
  <td>One is the loneliest number that you'll ever do.</td>
  <td>Two can be as bad as one. It's the loneliest number since the number one.</td>
  <td>Three blind mice, see how they run.
</tr>
<tr>
  <td>The rows have different background colors for easier readability.</td>
  <td>They alternate from here if you include more rows.</td>
  <td>Like a checkbook registry.</td>
</tr>
</table>
```

**Result**
<table>
  <tr>
    <th>One</th>
    <th>Two</th>
    <th>Three</th>
  </tr>
  <tr>
    <td>One is the loneliest number that you'll ever do.</td>
    <td>Two can be as bad as one. It's the loneliest number since the number one.</td>
    <td>Three blind mice, see how they run.
  </tr>
  <tr>
    <td>The rows have different background colors for easier readability.</td>
    <td>They alternate from here if you include more rows.</td>
    <td>Like a checkbook registry.</td>
  </tr>
</table>

### Markdown tables

Create an MD table by separating columns with a pipe `|`, and separating the header row for each column using hyphens `-`, as shown:

**Code**

``` no-highlight
|Header 1|Header 2|Header 3|Header 4|Header 5|
|--------|--------|--------|--------|--------|
|Content |looks   |nicer   |in      |tables  |
|Does    |it      |not     |?       |?       |
|        |        |        |        |        |
```

**Result**

|Header 1|Header 2|Header 3|Header 4|Header 5|
|--------|--------|--------|--------|--------|
|Content |looks   |nicer   |in      |tables  |
|Does    |it      |not     |?       |?       |


The preceding MD table displays cleanly, both in a code preview and when rendered. You don't have to be as careful when making tables in MD. For example:

**Code**

``` no-highlight
 Header 1 |Header 2 |Header 3 |Header 4|Header 5
 ----------|----------|----------|----------|----------
 This|table |is |a |bit
 messy |but |it |will|render
 nicely|too|!!||
```

**Result**

Header 1 |Header 2 |Header 3 |Header 4|Header 5
----------|----------|----------|----------|----------
This|table |is |a |bit
messy |but |it |will|render
nicely|too|!!||


<div class="panel tip">
That's not all! GitHub Flavored Markdown has a lot of options for formatting tables. Check <a href="https://help.github.com/articles/github-flavored-markdown" target="_blank">
this site</a> for more information.
If you prefer to use HTML, check <a href="http://www.w3schools.com/html/html_tables.asp" target="_blank">
this site</a>, and also try out the <a href="http://html-tables.com/" target="_blank">
simple tables generator</a>.
</div>
</br>

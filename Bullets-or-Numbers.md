---
title: Bullets or Numbers
---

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

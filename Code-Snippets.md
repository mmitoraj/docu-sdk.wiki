---
title: Code Snippets
---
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

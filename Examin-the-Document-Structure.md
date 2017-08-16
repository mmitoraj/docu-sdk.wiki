---
title: 'Examine the Document Structure'
type: 'Basics'
---

Product documentation consists of a set of documents. Each document, including release notes, consists of two parts: **Metadata** and **Content**. The following example illustrates the required structure:

``` no-highlight
---
metadata: value or text string
another_metadata: value or text string
---

The content of your file.
```

The next metadata example shows a document titled "Metadata and Content", which appears in the "Structure" section in the left-side navigation:

``` no-highlight
---
title: Metadata and Content
type: Structure
---

This is an example of file content written in <strong>HTML</strong> and **Markdown**.
```

### Metadata

Metadata is required for documents to display properly in the Dev Portal or the Knowledge Hub. The metadata varies depending on the document type. It is important to use the exact format. See the <a href="#Metadata">Metadata</a> section to find templates for each document type. Incorrect values can cause the document to display improperly, not to have the correct navigation, or sometimes not to display at all.

For instance, you can use the following metadata:
1. **title**: This defines the title of the document.
2. **type**: This metadata groups documentation together, mainly for the purposes of left-side navigation. Multiple documents that use the same **type** generate a grouping. For example, if you have multiple tutorials, you can group them below a navigation node called **Tutorials**. You can see an example of this grouping in the <a href="/services/document/latest/index.html">Document</a> service.

The only exception to the rule that requires metadata is when your document contains content that is reused in multiple documents. See the <a href="#ReuseContent">Reuse Content</a> section for more details and to learn about partials.

<div class="panel note">
The preceding metadata examples and descriptions are samples for the most commonly-used metadata. Some functionality is strictly required, while other features have more flexibility. Always check the <a href="#Metadata">Metadata</a> section for the latest templates. For example, <strong>Release Notes</strong> have their own special metadata.
</div>

### Content

The content is the part of the file that includes the body of your document, and displays on the website after publishing. The content is usually written in HTML syntax. There is also a plug-in that enables composition in Markdown (MD), and even a mix of HTML and MD. The composition choice is a personal preference, but being a simplified markup language, MD has some limitations. For example, you can only use HTML in <a href="#Panels">panels</a>.

You can learn about HTML and MD syntax from the following sources:

* HTML: http://www.w3schools.com/html/default.asp
* Markdown: http://daringfireball.net/projects/markdown/syntax

Use the customized <a href="#ContentEditor">Content Editor</a> to see how your MD and HTML display in the Dev Portal.

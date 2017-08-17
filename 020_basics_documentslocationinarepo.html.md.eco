---
title: 'Location of Documents in a Repository'
type: 'Basics'
---

Use the Git solution and follow all the rules for document structure to write all the necessary documentation for your product, including release notes. Next, create the folder structure in your repository to store all the files. Then, place your documents in the right location.

In a repository, the **docu** directory is the root directory for documentation. The **docu** directory has the following folder structure beneath it:

```
- files
- partials
- release_notes
- internal
  - files
  - partials
  - release_notes
```

The following is a description of each folder.

* The **files** folder contains the main documentation files. Since the files can either be HTML only, or a mixture of HTML and MD, most files have either an **.html** or **.html.md** extension. For example, **overview.html.md**. If needed, create an **img** and a **download** folder in the **files** folder. See the note following this list for file ordering information.
* The **partials** folder contains files with reusable content. For more details, read the <a href="#ReuseContent">Reuse Content</a> section.
* The **release_notes** folder contains the release notes for your project. If needed, create an **img** and a **download** folder in the **release_notes** folder.
* The **internal** folder contains content that is available only for the internal audience, such as `devportal.yaas.io/internal`. Inside this folder, you can create the same **files**, **partials**, and **release_notes** folders described previously.

<div class="panel note">
The Dev Portal uses the numerical designation in each file name to determine the order of topics in the navigation. Order your files using the following naming convention:
  <ul>
    <li>01_first_filename.html</li>
    <li>02_another_file.html</li>
    <li>10_next_section.html</li>
  </ul>
As seen in the example, if your prefix is two digits, use a leading zero for numbers 1-9. For example, 01 and 02. If your prefix is three digits, use one or two zeros where appropriate. For example, 001 or 025.
</div>

<div class="panel info">
If you use Cloud Foundry to deploy your service, but do not want to send your documentation to Cloud Foundry during the deployment, you can avoid it. First, create the **.cfignore** file in the root of your project if there is none. Then, in the file, add a line with the path to the documentation. For example, add the line `email-service/docu`.
</div>

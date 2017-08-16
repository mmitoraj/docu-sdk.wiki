---
title: 'Overview'
---
YaaS uses the **Documentation SDK** to publish documentation in the <a href="https://devportal.yaas.io/" target="\_blank">Dev Portal</a> and the <a href="https://knowledge.yaas.io/" target="\_blank">Knowledge Hub</a>. Use the SDK to document your API.

The Documentation SDK is a tool that allows you to create and deliver documentation content and release notes, without being dependent on a YaaS API. The documentation source files are stored directly in your application source code repository so you can work on documents and code in parallel, using the same tools and flows. The content development process is a part of the continuous delivery cycle of your software. Release your documentation, application, and release notes at the same time.

The Documentation SDK provides all the necessary technical guidelines for how to write and publish documentation. Follow the defined set of rules to structure your documents accordingly, and to find out how to store them. Try the different possibilities for content display presented in the <a href="#BasicFormatting">Syntax</a> section, and see your content in a preview using the <a href="#ContentEditor">Online Editors</a>. Finally, learn how to successfully publish your documents.

### Technical scope

The Documentation SDK allows you to generate your product documentation. In the Documentation SDK, "generating" your documentation means compiling one or more static web pages that you can host anywhere you want. You can use this SDK locally on your machine when writing your product content. You can also use it on a server, automated through continuous integration tools such as Travis CI or Jenkins. One of the elements of the open source Documentation SDK is the Dev Portal, where you can build your documents. Your use cases can differ depending on your organization's structure and development cycles. The SDK is flexible enough so that you can decide, on your own, how you use it and how you automate it.

The SDK makes it possible to distribute the content in different locations. This approach is called distributed source publishing. Imagine your product consists of 40 different documentation topics. You can document them all in one portal, but store content sources in 40 different repositories, managed by different teams using [Git](https://git-scm.com/).
# Working with Markdown code
As text blocks in Quarto documents consist of Markdown code, it is necessary to have a basic understanding of the most important Markdown syntax and commands. In this introduction, we try to provide you with the most important code and examples. Should you require a more comprehensive training on Markdown, or need to look up very specific syntax, we refer you to the Markdown reference website [here](https://www.markdownguide.org/).

Note that Markdown and its syntax is used in a suite of applications, not just for Quarto files. This includes, amongst others, documentation of other document types such as readme files, formatting of many websites, and a lot of instant messaging applications, including often used applications such as Discord and Microsoft Teams messages. Even if you yourself are not always writing the Markdown code, it is in the background converted and stored in Markdown Syntax. Even these wiki pages on github, are written using Markdown syntax. Consequently, learning the Markdown syntax has several additional uses, and is definitely worth the effort.

# 3.1 General guidelines and best practices
Before getting into specific examples, here are a list of best practices, to keep in mind when using Markdown syntax. Some of these may be clearer after going through the specific types of Markdown commmands and code, but we have placed this list at the start, as an easy reference in case you need a refresher.

* When using specific commands (#, 1. *, etc.), ensure that a whitespace is included after the command, otherwise it may not be interpreted correctly. For example in `# Title example`, the hash symbol (#) will be interpreted as a header command, but in `#Title example`, it will be simply interpreted as part of the text.
* Be mindful when using whitespaces at the end of text. A double whitespace `  ` at the end of the line will be interpreted as a linebreak, but can easily be missed. If you want to avoid confusion when creating linebreaks, use the `<br>` command.


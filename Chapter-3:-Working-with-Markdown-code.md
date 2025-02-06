# Working with Markdown code

As text blocks in Quarto documents consist of Markdown code, it is necessary to have a basic understanding of the most important Markdown syntax and commands. In this introduction, we try to provide you with the most important code and examples. Should you require a more comprehensive training on Markdown, or need to look up very specific syntax, we refer you to the Markdown reference website [here](https://www.markdownguide.org/).

Note that Markdown and its syntax is used in a suite of applications, not just for Quarto files. This includes, amongst others, documentation of other document types such as readme files, formatting of many websites, and a lot of instant messaging applications, including often used applications such as Discord and Microsoft Teams messages. Even if you yourself are not always writing the Markdown code, it is in the background converted and stored in Markdown Syntax. Even these wiki pages on github, are written using Markdown syntax. Consequently, learning the Markdown syntax has several additional uses, and is definitely worth the effort.

## 3.1 General guidelines and best practices

Before getting into specific examples, here are a list of best practices, to keep in mind when using Markdown syntax. Some of these may be clearer after going through the specific types of Markdown commmands and code, but we have placed this list at the start, as an easy reference in case you need a refresher.

* For clarity, it is typically recommended to separate different parts of your document (e.g. headings and texts) using a blank line. That is, write the command for the heading one line 1, leave line 2 completely blank, and then start your paragraph on line 3.
* When using specific commands (#, 1. *, etc.), ensure that a whitespace is included after the command, otherwise it may not be interpreted correctly. For example in `# Title example`, the hash symbol (#) will be interpreted as a header command, but in `#Title example`, it will be simply interpreted as part of the text.
* Be mindful when using whitespaces at the end of text. A double whitespace `  ` at the end of the line will be interpreted as a linebreak, but can easily be missed. If you want to avoid confusion when creating linebreaks, use the `<br>` command.
* Avoid using indentation (whitespaces, tabs), to indent paragraphs. Instead, you can use the html command `&nbsp;` to create a whitespace. 

## 3.2 Creating headings and paragraphs

### 3.2.1 Headings

Headings in Markdown can be created using the hash (#) symbol. This allows you to create different levels of heading, ranging from 1 (highest level heading) to 6 (lowest level heading), depending on the number of hash symbols that are placed sequentially. Note that to make clear, that the hash symbol(s) represent a heading command, you need to include a whitespace at the end of the sequence of has symbols. For example, the following code can be used to create the six levels of headings.

* `# Heading level 1`
* `## Heading level 2`
* `### Heading level 3`
* `#### Heading level 4`
* `##### Heading level 5`
* `###### Heading level 6`

### 3.2.2 Paragraphs

Paragraphs can simply be created by writing text without any starting command (such as headers). Note that to separate two paragraphs, you need to separate them using an empty line. For example:

This is paragraph 1.

This is paragraph 2.

If your paragraph contains line breaks, you can create those either by using a double whitespace, or by including a linebreak `<br>` command. We recommend the latter approach, as it is less prone to error. For example, the text below is an example, where we included a linebreak between the two sentences:

This is the first sentence of the paragraph.<br> And this is the second sentence of the same paragraph.

Note that in this case, the sentences are closer together compared to the previous case, as they both belong to the same paragraph. In the markdown code, this is written as `This is the first sentence of the paragraph.<br> And this is the second sentence of the same paragraph.`

## 3.3 Creating emphasis

### 3.3.1 Bold and italic

Often, you may wish to highlight certain aspects of your texts, by making the text bold, or changing the text to italic. This can be done easily using Markdown, through the use of the asterisk (*) and the underscore (_) symbol. The asterisk and underscore command can be used interchangeably, as long as opening and closing symbols are matched. Depending on the number of symbols used, a text can be made bold (single symbol), italic (two symbols), or both (three symbols).

For example, to create an italic text, you can use the following options:
* `This is *option 1*`: This is *option 1*
* `This is _option 2_`: This is _option 1_
* `But this _doesn't work*`: But this _doesn't work*

Similarly, for bold text:
* `This is **option 1**`: This is **option 1**
* `This is __option 2__`: This is __option 1__
* `But only if _*opening and closing symbol match_*`: But only if _*opening and closing symbol match_*

For a text that is both bold and italic
* `You can use ***three times the same symbol***`: You can use ***three times the same symbol***
* `Or mix _**asterisk and underscore**_`: Or mix _**asterisk and underscore**_
* `But also here *_*symbols must match**_`: But also here *_*symbols must match**_

Note that you can also use the commands to make letters inside a word bold or italic, but only using asterisks, not using underscores! For example:
* `This is it*ali*c and this is b**old**d`: This is it*ali*c and this is b**ol**d
* `This is not it_ali_c but this is b**old**d`: This is not it_ali_c but this is b**ol**d

### 3.3.2 Underlined text

Markdown does not have explicit syntax for underlined text, therefore it is generally recommended to use bold and italic instead for emphasis. Should you really need some underlined text, you can resort to html code, as it is also interpreted by markdown. For example, the command:

`<u>This text would me made underlined using html syntax.</u>`

is rendered as:

<u>This text would me made underlined using html syntax.</u>

## 3.4 Block quotes and code blocks

When creating your Quarto documents, you may want to include text quotes in your text blocks. Markdown has syntax to create both block quotes, and code snippets, and code blocks that you can use.

### 3.4.1 Block quotes
Block quotes are created using the "larger than" (>) symbol, at the start of the line, followed by a whitespace. For example, the code `> This is a block quote.`, can be used, to render the following text, enclosed in a block quote:

> This is a block quote.

Note that you can also use this approach to create a multi-line block quote, simply by writing several subsequent lines starting with the ">" symbol:

> This is the first line of the block quote.
> And this is the second line

You can even created nested block quotes, by following up a first block quote (e.g. `> This is the outer block quote`), with a second block quote, starting with two (or more if you wish to go to even further levels) ">" symbols (e.g. `>> This is the inner block quote`). The example here, for example, is displayed as:

> This is the outer block quote
>> This is the inner block quote

### 3.4.2 Code snippets

Similarly, you can embed code snippets in your code, using the backtick symbol, for example:
\`This is a code snippet\`

This is rendered is markdown as:
`This is a code snippet`

You may note, this is the exact code, we have so far used in this introduction, whenever we showed an example of a command/code.

### 3.4.3 Code blocks
When you need to include longer chunks of code in your text, you may want to use a code block, as the code snippets are only useful for single lines. In Markdown, code blocks are created using indented text (one tab, or four whitespaces). Hence, the importance to avoid whitespaces at the start of regular whitespaces/paragraphs, as it may be wrongly interpreted. For example, the following code block contains three lines of code for the R programming language:

    #Clear memory, and load the tidyverse package
    rm(list=ls())
    library(tidyverse)

## 3.5 Lists

Often, we may also want to list or enumerate items in our documents. Here, markdown also supports the creation of both unordered and ordered lists.

### 3.5.1 Unordered lists

Unordered lists can be created using asterisk (*), plus (+), or dash (-) symbols, followed by a whitespace, for example `* `. Each line starting with such a symbol plus whitespace will be interpreted as a list element. Note that it does not matter which symbol you use, as long as you use the same symbol for one list: they will all simply be interpreted as list symbols. as long as they follow one after the other, without an empty line after an element. For example, the following Markdown example:

\* First list element <br>
\* Second list element <br>
\* Third list element <br>

will be converted into the following list:
* First list element
* Second list element
* Third list element

Adding an empty line or linebreak, will end the list, or using a different symbol, will start a new list. For example:

\* First list element <br>

\* Second list element <br>
\- Third list element <br>

will be interpreted as three lists, each containing a single element:
* First list with one element

* Second list with one element
- Third list with one element

Note how the space between the different lines is larger than in for the first example.

### 3.5.2 Ordered lists
Ordered lists function very similar to the unordered ones, with the main difference, that instead of one of the aforementioned symbols, one has to use numbers, followed by a full stop and whitespace (e.g. `1. `). The exact number does not matter, and can even be repeated, with the one exception that the first element of the list has to start with the number you wish to start with. Any subsequent element can be given any number, but note that the list will disregard the value of the number, and simply use subsequent numbers starting from 1 for the first list element.

For example, both:

1\. First element <br>
2\. Second element <br>
3\. Third element <br>

and 

1\. First element <br>
1\. Second element <br>
1\. Third element <br>

Will create the same list, namely, first case:

1. First element
2. Second element
3. Third element

and second case:
1. First element
1. Second element
1. Third element

However, the example:

2\. First element <br>
2\. Second element <br>
2\. Third element <br>

will start with the number 2:

2. First element
2. Second element
2. Third element

### 3.5.3 Creating multi level lists
When creating lists, you can also create multiple levels to that list. This is done by adding a tab (4 whitespaces), for each level you wish to add to the list. Say for example, that I wish to create a numbered list with 3 levels, I can do so with:

1\. First element level 1 <br>
1\. Second element level 1 <br>
&nbsp;&nbsp;&nbsp;&nbsp;1\. First element level 2 <br>
&nbsp;&nbsp;&nbsp;&nbsp;1\. Second element level 2 <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1\. First element level 3 <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1\. Second element level 3 <br>
1\. Third element level 1 <br>

Which looks like this, when rendered:
1. First element level 1 <br>
1. Second element level 1 <br>
    1. First element level 2 <br>
    1. Second element level 2 <br>
        1. First element level 3 <br>
        1. Second element level 3 <br>
1. Third element level 1 <br>

Similarly, for the unordered list:

\* First element level 1 <br>
\* Second element level 1 <br>
&nbsp;&nbsp;&nbsp;&nbsp;\* First element level 2 <br>
&nbsp;&nbsp;&nbsp;&nbsp;\* Second element level 2 <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\* First element level 3 <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\* Second element level 3 <br>
\*  Third element level 1 <br>

Which looks like this, when rendered:
* First element level 1 <br>
* Second element level 1 <br>
    * First element level 2 <br>
    * Second element level 2 <br>
        * First element level 3 <br>
        * Second element level 3 <br>
*  Third element level 1 <br>

### 3.5.4 Mixing list types
Note that when creating list types, it is also possible to mix both ordered and unordered lists. For example, the following case:

\* First element level 1 <br>
\* Second element level 1 <br>
&nbsp;&nbsp;&nbsp;&nbsp;1\. First element level 2 <br>
&nbsp;&nbsp;&nbsp;&nbsp;1\. Second element level 2 <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\* First element level 3 <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\* Second element level 3 <br>
\*  Third element level 1 <br>

Would be rendered as:
* First element level 1 <br>
* Second element level 1 <br>
    1. First element level 2 <br>
    1. Second element level 2 <br>
        * First element level 3 <br>
        * Second element level 3 <br>
*  Third element level 1 <br>

## 3.6 Adding images
One can also import any images into the Markdown document. This is exactly what also has been done for these introduction materials, whenever you see an image embedded in the text. Note that all of those images are stored within the Github repository, and can be added, by referencing them through Markdown syntax.

To embed an image, you can use the following code `![alt text](folder/filename.png)`. In this code, the part between the square brackets, is the alt text you want to have for your image, and the part between round brackets is the path. Note, that to ensure this works well, the images should be stored in the same folder as the markdown/Quarto file itself (for example in a subfolder called "images". Then, you can refer to the images with the command `![alt text](images/filename.png)`. In case of this github wiki, the code is slightly different, as we now need to refer to the web-address, where the image is stored. In this case, the code for the example below is `![The Quarto rendering process](https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_003_Process.png)`. With this code, we can call the image that you saw before, showing the Quarto rendering process.

![The Quarto rendering process](https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_003_Process.png)

## 3.7 Adding links and emails
We may also want to add links and addresses to our text, either literal, or under another text. Adding direct links is very straightforward, and involves adding the weblink or email-address, in between smaller than (<) and greater than (>) symbols. For example, we can add the link to the Quart website by using the following syntax: `<https://quarto.org>`, which shows up as <https://quarto.org>.

Sometimes, especially when link addresses are very long, we may want to have them hidden under a text. Say for example that we want to refer to the figure we embedded before, adding the entire link will break up the flow of the text quite badly. In this case, we can format the link, almost the same way as we embedded the figure, but now be removing the exclamation mark. For example, say that I want to reference that figure using the text [this link](https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_003_Process.png), we can do this by using the syntax `[this link](https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_003_Process.png)`. Note that you now can simply click "this link", in the previous sentence, to navigate to the figure.

An additional benefit, of using this approach, is that we can also format this text with the link further. For example, if I want to display that you can email ZHAW Services research data, I can create a bold version, by formatting the link with the syntax we saw before. I could write, please **[contact us here](mailto:researchdata@zhaw.ch)**, to create a bold link text. This specific example, is achieved with the syntax `**[contact us here](mailto:researchdata@zhaw.ch)**`

## 3.8 Escaping characters
One final note on the syntax of Markdown is the use of escaping characters. In the previous segments, we've seen many uses of symbols to create formatted texts in Markdown. However, what happens, if you want to display those characters in your text. For example, how comes that the examples for the lists were in the first example not interpreted, but in the second case, they were interpreted and formatted? This is where escape characters come in. These character allow us to tell Markdown, to ignore whatever symbol follows next. As in several other languages/syntaxes, the Markdown escape character is the backslash `\`. For example, if I have the following syntax `**This text is bold**`, it will be rendered as a bold text:

**This text is bold**

In contrast, if we place escape characters in front of the asterisks, the asterisks themselves will not be interpreted, and instead be displayed as text. Therefore this syntax: `\*\*This text is not bold\*\*`, will be displayed as non-bold text, with the asterisks on both sides:

\*\*This text is not bold\*\*

## 3.9 Further information

Now that you've had an introduction in Markdown syntax, we can start creating some Quarto documents. If you require any more information, you can check out the [extended syntax](https://www.markdownguide.org/extended-syntax/) section on the Markdown website, or if you have other problems that you can't resolve, feel free to contact ZHAW Services Researchdata for additional support.
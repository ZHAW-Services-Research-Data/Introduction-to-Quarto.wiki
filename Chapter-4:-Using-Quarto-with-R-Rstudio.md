# Using Quarto with R/Rstudio

In this chapter, we will introduce to you, how to make Quarto documents with R code/using Rstudio. Concerning the topics and examples, the contents of this chapter is identical to those of chapter 5. The only difference being, that chapter 4 focusses on the use of R/Rstudio, and chapter 5 on the use of Python/Jupyter.

Note that the instructions for installing the necessary packages are discussed in chapter 2, so we refer you to this chapter, if you haven't installed Quarto yet on your device.

In this chapter, we will first cover how you can create Quarto documents, how you can customize the output and formatting, and how to add and customize text and code blocks in your document. Then, we will present a number of guided exercises to create template documents using Quarto. The .qmd files of these templates will also be stored on this repository, so you can use them as a basis for creating your own Quart reports, documents, or presentations.

## 4.1 Creating a first Quarto document
We can not start creating a first Quarto document. As discussed before, the reason we suggest using Rstudio as a code editor, is that there is built-in support for making and editing Quarto documents. We can therefore start creating a document with a few easy steps.

### 4.1.1 Opening a new document
* First, open Rstudio, and click on "File" --> "New file", and a list should appear. In this list, you can select either "Quarto document" or "Quarto presentation".
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_004_NewFile.png]]
* By selecting "Quarto document", a new pop-up will be opened, where we can provide some information about our new Quarto document, such as the title and author, and define the settings for the output format, the document should have.
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_005_NewDocument.png]]
* For the output of a document, you can select either html (the output will be an html report, that can be opened using a browser), word (the output will be a word document), or pdf (the output will be a pdf file).
    * Note that you can also select other options when making a presentation, or an interactive output file, but we'll discuss those cases in more detail in next parts of this chapter.
* For now, you can give your document a title, add you name as the author, and select the html output.
* Note that the window also asks us to provide the engine to create the document. As you are currently working in R, you should make sure that "Knitr" is selected. Normally, Rstudio will have already selected Knitr for you.
* Then, press "Create", to make your file.

### 4.1.2 Layout of the editor and file
* After clicking on "Create", Rstudio should have made your first document for you. It should look something like this:
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_006_NewDocument.png]]
* Soon, you'll start editing it, but before that, let's quickly go over the different elements of the editor, and the file itself.
* In the file, you can distinguis the three elements of Quarto files, that we talked about before:
    * At the top, between the three dashes, we can see the YAML header, where the title, author, and settings are defined:
&nbsp;&nbsp;&nbsp;&nbsp;[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_007_Header.png]]
    * Below the header, in white, you'll see the text (Markdown) blocks:
&nbsp;&nbsp;&nbsp;&nbsp;[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_008_TextBlock.png]]
    * Finally, in grey, you'll see the code blocks:
&nbsp;&nbsp;&nbsp;&nbsp;[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_009_CodeBlock.png]]
        * Note that you can run each code block, by pressing the green arrow in the upper right corner.
* When creating new documents, Quarto documents are typically opened in the "Visual mode", which shows (approximately), what the output document looks like. While working, it may however be useful to switch to the "Source mode", where you can see the raw Quarto file. To switch between the two modes, you can use the buttons in the upper left corner of the editor:
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_010_ModeSwitch.png]]
* This is an example, of what the document looks like, when switching to the "Source mode":
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_011_SourceMode.png]]
* Working in source mode can give some more flexibility and options for editing the code. However, it is perfectly possible to work in either mode, and in the end, it's a matter of preference which mode you choose to work in.

### 4.1.3 Rendering Quarto documents
* After creating documents, they are stored as Quarto files, and can show the approximate view of the report in the visual mode. However, the final document (be it word, pdf, or html), will only be created once you render the document.
* Rendering the document makes it go through the processing steps, as we explained them in Chapter 1.4.2.
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_003_Process.png]]
* In Rstudio, you can render the document, by clicking the "Render" button at the top of our document.
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_012_Render.png]]
* You can also check the box, that your file should be rendered each time you save your Quarto (.qmd) file.
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_013_RenderSave.png]]
* After rendering your Quarto file, it will create the output document (alongside some other files, such as a folder with graphs, etc) in the folder where your Quarto file had been saved.
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_014_RenderSave2.png]]
* For example, for the file we created so far, the output html file should look as follows:
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_015_RenderSave3.png]]

## 4.2 Using code blocks
In this part of the materials, you'll learn how to use code blocks in Quarto documents. Code blocks, containing either Python code, or R code, depending on the environment you are working in, can be used to process commands, to for example perform data processing steps, data analysis, create figures and graphs, or to extract and display results or values from your data/statistical analyses.

As you've seen above, code blocks appear in your Quarto documents as the grey-shaded blocks in the Quarto document, and the final rendered documents:
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_009_CodeBlock.png]]

### 4.2.1 Creating code blocks
When working in Rstudio, there are two ways in which you can add a code block to your code:
1. The first option, is to use the "insert a new code chuck" button, at the top right of the editor:
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_016_Insert.png]]
    * For the example, we will make a new code chunck, in which we clear the memory of the system, by creating a code chunk, with the code `rm(list=ls())`. This looks as follow in the "Visual mode":
&nbsp;&nbsp;&nbsp;&nbsp;[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_017_Insert2.png]]
    * Note the head of the code blook, containing `{R}`. This tells Quarto, that the respective code chunk is R-code.
2. The second possibility, is to manually add a code block when using the "Source mode". Remember from the MArkdown chapter, that we can add multi-line code blocks, by enclosing sections of the text with three backticks (\`\`\`) before and after. This is exactly how we also make the code blocks in Quarto, with the one exception, that we need to specify the language of the code. To create an R code block, start your block with `\`\`\`{R}`, and end it with `\`\`\``. In this example, let's create a code block to load the tidyverse package, by adding the code `library(tidyverse)` in the code block:
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_018_Insert3.png]]
    * Should you not have the tidyverse package installed on your computer, you can install it by running the code `install.packages("tidyverse")` in R.


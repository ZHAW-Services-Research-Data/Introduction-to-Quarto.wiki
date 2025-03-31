# Working with Quarto

In this chapter, we will introduce to you, how to make Quarto documents with R code/using Rstudio or with Python using Visual Studio Code. For each programming language, we included also some guided examples/templates for Quarto documents (R: Chapter 5, Python: Chapter 6). Note that most of the images are taken from Rstudio, but they should be equivalent when working with Python in for example Visual Studio Code. Should there be important differences between the two environments, we have provided images both using R/Rstudio and Python/Visual Studio Code.

Note that the instructions for installing the necessary packages are discussed in chapter 2, so we refer you to this chapter, if you haven't installed Quarto yet on your device.

In this chapter, we will first cover how you can create Quarto documents, how you can customize the output and formatting, and how to add and customize text and code blocks in your document. This part is more theoretical, explaining how you can use and modify Quarto documents. Then, we will present a number of guided exercises to create template documents using Quarto. The idea of these exercises is to create the templates along with the instructions. However, the .qmd files of these templates will also be stored on this repository, so you can use them as a basis for creating your own Quarto reports, documents, dashboards, or presentations.

## 4.1 Creating a first Quarto document
We can not start creating a first Quarto document. As discussed before, the reason we suggest using Rstudio as a code editor, is that there is built-in support for making and editing Quarto documents. We can therefore start creating a document with a few easy steps. If you are using for example Visual Studio Code for Python, you may need install the extension for Quarto first, as described in Chapter 2.

### 4.1.1 Opening a new document
#### 4.1.1.1 R/Rstudio
* First, open Rstudio, and click on "File" --> "New file", and a list should appear. In this list, you can select either "Quarto document" or "Quarto presentation".
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_004_NewFile.png]]
* By selecting "Quarto document", a new pop-up will be opened, where we can provide some information about our new Quarto document, such as the title and author, and define the settings for the output format, the document should have.
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_005_NewDocument.png]]
* For the output of a document, you can select either html (the output will be an html report, that can be opened using a browser), word (the output will be a word document), or pdf (the output will be a pdf file).
    * Note that you can also select other options when making a presentation, or an interactive output file, but we'll discuss those cases in more detail in next parts of this chapter.
* For now, you can give your document a title, add you name as the author, and select the html output.
* Note that the window also asks us to provide the engine to create the document. As you are currently working in R, you should make sure that "Knitr" is selected. Normally, Rstudio will have already selected Knitr for you.
* Then, press "Create", to make your file.

#### 4.1.1.2 Python/Visual Studio Code
* When working with Visual Studio Code, click on File --> New file --> Quarto Document
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Pythontemplate_001.png]]
* Unlike in Rstudio, you will manually need to define the renderer for the document, and the output type. This can be done by adding the following code (showing an example for html ouput and rendering using a Python 3.X installation) to the YAML header of your Quarto document.
```
format: html
jupyter: python3
```

### 4.1.2 Layout of the editor and file
* After clicking on "Create", Rstudio/Visual Studio Code should have made your first document for you. It should look something like this:
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_006_NewDocument.png]]
* Soon, you'll start editing it, but before that, let's quickly go over the different elements of the editor, and the file itself.
* In the file, you can distinguish the three elements of Quarto files, that we talked about before:
    * At the top, between the three dashes, we can see the YAML header, where the title, author, and settings are defined:
&nbsp;&nbsp;&nbsp;&nbsp;[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_007_Header.png]]
    * Below the header, in white, you'll see the text (Markdown) blocks:
&nbsp;&nbsp;&nbsp;&nbsp;[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_008_TextBlock.png]]
    * Finally, in grey, you'll see the code blocks:
&nbsp;&nbsp;&nbsp;&nbsp;[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_009_CodeBlock.png]]
        * Note that you can run each code block, by pressing the green arrow in the upper right corner.
* When creating new documents, Quarto documents are typically opened in the "Visual mode" in Rstudio, which shows (approximately), what the output document looks like. While working, it may however be useful to switch to the "Source mode", where you can see the raw Quarto file. To switch between the two modes, you can use the buttons in the upper left corner of the editor:
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_010_ModeSwitch.png]]
* This is an example, of what the document looks like, when switching to the "Source mode":
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_011_SourceMode.png]]
* Working in source mode can give some more flexibility and options for editing the code. However, it is perfectly possible to work in either mode, and in the end, it's a matter of preference which mode you choose to work in.
* When using Visual Studio Code, documents are standard opened in source mode, but you can switch to visual mode, by right clicking in the document, and selecting "Edit in Visual Mode".. Note that this requires the Quarto extension to be installed.

[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_038_VisualMode.png]]


### 4.1.3 Rendering Quarto documents
* After creating documents, they are stored as Quarto files, and can show the approximate view of the report in the visual mode. However, the final document (be it word, pdf, or html), will only be created once you render the document.
* Rendering the document makes it go through the processing steps, as we explained them in Chapter 1.4.2.
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_003_Process.png]]
* In Rstudio, you can render the document, by clicking the "Render" button at the top of our document.
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_012_Render.png]]
* In Visual Studio Code, you can do the same, by clicking the render button at the top right of your editor.
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_039_VSC_render.png]]
* In Rstudio, you can also check the box, that your file should be rendered each time you save your Quarto (.qmd) file.
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_013_RenderSave.png]]
* After rendering your Quarto file, it will create the output document (alongside some other files, such as a folder with graphs, etc) in the folder where your Quarto file had been saved.
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_014_RenderSave2.png]]
* For example, for the file we created so far, the output html file should look as follows:
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_015_RenderSave3.png]]

## 4.2 Using code and text blocks
In this part of the materials, you'll learn how to use code and text blocks in Quarto documents. Code blocks, containing either Python code, or R code, depending on the environment you are working in, can be used to process commands, to for example perform data processing steps, data analysis, create figures and graphs, or to extract and display results or values from your data/statistical analyses. Text blocks, on the other had, are used to write accompanying text to your code blocks. They can be used to comment on your statistical analyses, interpret figures, create structure in your documents using headers, etc.

* As you've seen above, code blocks appear in your Quarto documents as the grey-shaded blocks in the Quarto document, and the final rendered documents:
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_009_CodeBlock.png]]

### 4.2.1 Creating code blocks
When working in Rstudio, there are two ways in which you can add a code block to your code:
1. The first option, is to use the "insert a new code chuck" button, at the top right of the editor:
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_016_Insert.png]]
    * For the example, we will make a new code chunck, in which we clear the memory of the system, by creating a code chunk, with the code `rm(list=ls())`. This looks as follow in the "Visual mode":
&nbsp;&nbsp;&nbsp;&nbsp;[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_017_Insert2.png]]
    * Note the head of the code blook, containing `{R}`. This tells Quarto, that the respective code chunk is R-code.
2. The second possibility, is to manually add a code block when using the "Source mode". Remember from the Markdown chapter, that we can add multi-line code blocks, by enclosing sections of the text with three backticks (\```) before and after. This is exactly how we also make the code blocks in Quarto, with the one addition, that we need to specify the language of the code. To create an R code block, start your block with \`\`\`{R}, and end it with \`\`\`. In this example, let's create a code block to load the tidyverse package, by adding the code `library(tidyverse)` in the code block:
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_018_Insert3.png]]
    * Should you not have the tidyverse package installed on your computer, you can install it by running the code `install.packages("tidyverse")` in R.
    * For Visual Studio Code, you can either insert a code cell with the short cut Ctrl+Shift+i, or by clicking the three dots on the upper right corner of the editor, and selecting the "Insert code cell" option:
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_040_VSC_new_cell.png]]

### 4.2.2 Creating/using text blocks
* Creating text blocks in Quarto is very simple: any piece of the quarto document, that is not either the YAML header, or a code block, will be treated as a text block. You can write in the text block using the markdown syntax, discussed in the previous chapter.

* In the strictest sense of the word, there are therefore no true text blocks: the entire document is treated as a whole. Contrary to the code blocks, where you can change the behaviour of individual blocks (see the next section), you can't easily change the formatting of a single text block. Instead, if you want to change the formatting of your text, you can either change the global settings of the document, using the YAML header at the top of the quarto(.qmd) file, or change the formatting of individual lines using the markdown syntax, or html code. Changing global options with the YAML header will be discussed later in this chapter.

### 4.2.3 Setting code block options
* In some cases, we may want to modify the way our code blocks return output or behave. For example, take the case from above, where we loaded the Tidyverse package. If you would open the final html document, you would see that this code returns a bunch of information, such as some warnings and some information of potential conflicts:
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_019_output.png]]

* This may be useful for you to know, but it is likely not informative to include in your report or presentation. You can change the behaviour of code chunks, by adding specific commands, starting with `#|`, at the top of the code chunk. These commands follow YAML syntax, justas the header of the Quarto file, and can be used to a number of effects, some of which we will discuss below. To work through the different options, we will use another exercise document. You can find the .qmd for the document under [this link](https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/Guided-exercises/Exercise02_CodeOptions/Exercise_02.qmd):
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_020_example.png]]

#### 4.2.3.1: Disabling code chunks and modifying code output
* Several commands can be used to either disable the code chunk itself, or to change how it returns output.

  * eval: This options can be used to prevent a code chunk from being run. This can be especially useful, when one is still developing the analyses, and you way want to disable certain steps (e.g. certain analyses, or certain processing steps), without actually removing the code itself. To use this option, add the code `#| eval: false` to the top of your code chunk.

* To test this option, add the code `#| eval: false` in the first code block, where we calculate the multiplication. After running the script, we can still see the code, but in contrast to without the option, we no longer see the printed result. The value z does not exist in our script at this point, as the entire chunk of code where it has been calculated is not being evaluated by R, and the printed value is no longer visible.
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_021_example.png]]

  * echo: This option determines whether the code itself is included in the final document. It basically gives you an option to hide the code that you write. In contrast to eval, the code is still being run. 

* If we, for example, change the option we added before from `#| eval: false` to `#| echo: false`, we can see that the result is being printed, but the code itself is now no longer visible.
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_022_example.png]]

* You can easily test the difference yourself, if you want to test deeper: should you include` #| eval: false` in the first code chunk (remove it elsewhere), and then run the code, it would cause an error, as the third code chunk tries to use the value x, which is now not being created. In contrast, if you add `#| echo: false` to the first block, the code will no longer be visible, but the Quarto file runs normally, as in the background, x is being made.

  * output: Echo will only hide the code itself, but not the output that is being produced. To disable the output of a code chunk, you can add the command `#| output: false` to the top of the code chunk. This disables all output, that our code might produce in the R console.

* To test this, we can add the command `#| output: false` to the start of the third code chunk (alongside the `#| echo: false` command). Now, when we run the Quarto file, both the code and the output are no longer visible, but in the background, the commands are still being processed, and the value z has been created. To verify this, make a fourth cell, in which you only include two lines of code:
  * `print("This is the fourth cell")`
  * `print(x)`

* After doing so, the value of z (100) should still be printed, but only in this new fourth cell.
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_023_example.png]]

* Sometimes, however, we may only want to disable specific types of output from our cells. To give an example, let's remove the echo and output commands from our third cell, where we create and print the vale for z, and instead add the code `library(tidyverse)` to this code chunk. As you can see, the cell now produces a warning, telling us that there are some potential conflicts between the tidyverse package and other R-packages:
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_024_example.png]]

* If we include the `#| output: false` command, this warning disappears, but so does our printed value, that we wanted to keep:
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_025_example.png]]

* Here is where the warning and error commands come into play.
  * warning: This command can be used to enable or disable the output of warning messages in R or Python.
  * error: This command can be used to enable or disable the output of error messages in R or Python.

* In case you are not familiar with error and warning messages: errors generally indicate, that a command or piece of code did not run correctly, and leads to a stop of the code. Warnings in contrast, are a more gentle indications, telling us that the code did run, but perhaps not entirely as we expected. For example with the Tidyverse package, it is telling us that there are other packages loaded with functions that have the same name as some of the names in the Tidyverse package, which could lead to some confusion or unexpected behaviour. If we now instead of `#| output: false` include the command `#| warning: false`, we can see that the normal output is still being printed, but the warnings are no longer visible:
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_026_example.png]]

* Be aware: although it is usually good to disable warnings and errors in the final version of your report, it is usually better to leave them visible while you are working, to avoid potential mistakes.

* include: one final option for the visibility of output that we can change, is the "include" option. This option is basically a catch-all/override option, to disable any output from our code chunks.

* For example, if we add to our third cells the commands `#| warning: true` and `#| include: false`, the warnings as well as regular output will not be show, despite us specifying explicitly that warnings should be printed. This is because the "include" option has now overridden the "warnings" option.
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_027_example.png]]

#### 4.2.3.2 Changing labelling options
* The options of code blocks can also be used to change certain labels or names in your document. Here, you have three options you can change.
  * label: This option can be used to assign a label to your code block itself. This can help to create additional structure in your document, and provide some explanation on what the code chunk is being used for. For example, we can use the code `#| label: create_value_x`, to label our first code chunk.
  * fig-cap: This second option can be used to create captions to figures that are being created in a code chunk. For example, we could use the code `#| fig-cap: Fig.1` to create a caption Fig.1 for our figure.
  * fig-alt: This third option can be used to create alternate texts for figures that are being created in a code chunk. For example, we could use the code `#| fig-alt: Histogram` to create an alternative text, describing the figure as a histogram.

* These options are primarily used when cross-referencing to specific code blocks or figures, in your document. You may, for example, want to call a specific figure in a later code block, or look for a specific value from a code block (see the next section).


#### 4.2.3.3 Adding cross-references to images/tables
* After we've for example added a caption to a figure, we can refer to it in our text. This can be done by using the code `[@reference]` to cite other elements, for example the figure caption. As you'll also see below, this is exactly the same formatting as is used for adding citations to a Quarto document. This is, because citations are simply a special case of a cross-reference.


#### 4.2.3.4 Other code block options
* We provided here an overview of commonly used code block options, but the list we provided is by far not exhaustive. Other options include commands to change figure formatting, change other behaviour in output (for example options for including/excluding messages in the output), reading in files in code chunks, using prompts, etc. We will not discuss all these options here, but you can find a detailed list of all possibilities [under this link](https://quarto.org/docs/reference/cells/cells-knitr.html).

## 4.3 Changing the YAML header
* The YAML header can be used to change the global options for the formatting of the document, the output format, and the rendering options, as well as provide some information on the document. As you can see, when we in the previous examples we worked through, some of the options in the YAML header are created by default, when making the document, specifically, the title, author, standard editor mode (visual or source), and the output format (html in the example we worked through):

[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_028_header.png]]

* Several others can, however, be defined to customize your output. These options can be divided in the following categories:

  * Options for document information
  * Options for Quarto rendering process
  * Options for adding elements to the document and language settings
  * Options for changing text formatting
  * Options for changing figure/table formatting
  * Global options for code blocks

* We will discuss the most important options in the next sections. Keep in mind, that there may be additional options, in case you want to further customize your document. For a more exhaustive list, see [the following link](https://quarto.org/docs/reference/formats/opml.html). To get to know the settings, you can start working with the prepared [Quarto document here](https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/Guided-exercises/Exercise03_Header/Exercise03.qmd).

### 4.3.1 Document information
* In the first category, we can define information on our document itself. Some of this information, is already asked when creating the document, namely the title and date. We can however change these options in our YAML header, and add some additional information, such as the date the document was created or modified, abstract information, and DOI information. 

#### 4.3.1.1 General information
* When creating the document, you will typically need to fill out a name for the document, and (an) author names(s). If you then check your YAML header, you will notice these options are present as (for the presented example exercise):

  * `name: "Exercise 3: YAML header"`
  * `author: "Felix Moerman`

* You can change these later, to alter the name and author(s) that appear in your report. For example, try changing the title in the document to "Exercise 3: YAML header - changed version", and the author to your own name.
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_032_title.png]]

#### 4.3.1.2 Dates
* You can also provide information on the date(s) that you worked on the document. This can be especially useful if you will have different versions of the document over time, or in case you are collaborating on a report together with someone else, to make sure you can work on the latest version of the document. To add information for the dates, you have two options you can define.

  * date: This option is typically used to set the date on which you first created the document. Normally, you will leave this value unchanged afterwards. For example, we can add a starting date to our Quarto document, by adding `date: "08/20/2024"` to the YAML Header.
  * date-modified: This second options, is usually used to set when you have modified the current version of the document, to allow for easy tracking of the versions. For example exercises, we can add a modification date by assigning the current date to the date-modified option, for example: `date-modified: "08/22/2024"`

* Note that standard, Quarto may expect the format "mm/dd/yyyy", not "dd/mm/yyyy". Now that you have added both options, the header should look something like the following:
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_033_date.png]]

#### 4.3.1.3 Abstract
* We can also use the YAML header to add an abstract to our document. This may be especially useful, when using Quarto to create a manuscript or a report format. To add and modify the abstract, you can add the following commands to the YAML header:
  * abstract: Here, you can write your abstract between quotation marks. For the exercise, you can either write your own abstract, or otherwise add the following example to the YAML header: `abstract: "This exercise guides the user through some of the more commonly used options for the YAML header of a Quarto file. The presented options are a non-exhaustive list of options, that may be useful to know, when creating your own Quarto reports/dashboard/presentations."`
  * abstract-title: With this command, you can change the title under which the abstract is displayed in your document. For example, we can change the title from "Abstract" to "Summary", by adding the command `abstract-title: "Summary"` to the YAML header.

* After adding these changes to the header, the rendered document should look somewhat like this:
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_034_asbtract.png]]

#### 4.3.1.4 DOI
* Finally, we can also use the YAML header to provide information on the DOI of our document. This can be very useful, either if the Quarto document itself is published under a DOI, or if it is, for example, a report associated with a publication that has a DOI.

  * doi: You can provide doi information, by adding the command `doi: xxxx `, where you should replace the "xxxx" with your DOI number.

### 4.3.2 Adding elements to the document and language settings

#### 4.3.2.1 Adding a table of contents
* Quarto can automatically generate a table of contents for our documents. This table of contents is based on the headings that you have defined in your documents. It is therefore strongly recommended to be consistent with your numbering and header levels, to make sure your table of contents corresponds with the used numbering/ordering if your texts, or even better, to number your sections automatically. To add a table of contents, you can add the command `toc: true` to the YAML header. It should now appear in your document, for example here on the right side of the html output file:
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_029_toc.png]]

* Additionally, you can modify the table of contents, by defining to what level of depth (i.e. what level of the headers), the table of contents should be made. For example, adding the command `toc-depth: 3` to the YAML header, will limit the depth of the table of contents to header level 3. Aside from the depth of the table of contents, we can also change its title, using the toc-title command. We can, for example, change the title to "Contents" with the command `toc-title: Contents`:
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_030_toc.png]]

#### 4.3.2.2 Adding numbering of sections
* Standard, the sections (headers) of Quarto documents are not numbered. You can enable automatic numbering of sections in your document, by adding the `number-sections: true` command to the YAML header of your Quarto document. Note how, after setting the numbering to true, the sections are now numbered both in the headers themselves, and in the table of contents.
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_031_numbers.png]]

* If you further wish to customize the automatic numbering, you can adjust the starting number using the "offset" option. For example you can start numbering from 3, or from 2.2, you can add the command `number-offset: 2` or `number-offset: [2,1]` to your YAML header. Additionally, you can change the level of your headers as well, for example by changing the second level headers to a first level in the numbering, with the command `shift-heading-level-by: -1`.

#### 4.3.2.3 Managing citations and bibliography
* Especially when using Quarto to write documents such as reports, manuscripts, supplementary materials for papers, etc., it can be important to be able to included references and citations to other works. Luckily, it is also possible to manage citations and references using Quarto as well. To do so, you will need two things:

1. A bibliography (either as bibliography file stored in your project folder, or with the bibliography directly included in the YAML header of your Quarto file).
1. A citation style file included in your project folder.

* Additionally, if you are using a citation style with a short format for the journals, you may need to include a file containing the abbreviations of the journal names, to be used when formatting your citations. Below, we'll explain how you can set the settings for citations and bibliographies in your Quarto documents.

##### 4.3.2.3.1 Adding a bibliography file
* You can include your bibliography file either as a CSL file, or a bibtex file. Many citation management programs (e.g. zotero), will give you the option to export your collection of references in (one of) these formats, so feel free to export and use your own citation file. However, for the sake of this exercise, you can find an example bibtex file in the folder of exercise 3 [here](https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/Guided-exercises/Exercise03_Header/example_bibtex.bib). You can link this bibliography file in your Quarto document, by adding the following code to your YAML header section: `bibliography: "example_bibtex.bib"`. Note that if you used your own bibliography file, you may need to change "example_bibtex.bib" to the path of your own bibtex/CSL file.

##### 4.3.2.3.2 Adding a Citation Style File
* By adding the bibliography, Quarto can find our references, but it still does not know how to format them correctly. To add this information, we should add a Citation Style (csl) file. Csl files are structured XML files, containing the information on how to format citations for a journal. To read more about the project on citation style files, you can visit the the [CSL project site](https://citationstyles.org/), or you can find a collection of prepared csl files for many journals on their [github page](https://github.com/citation-style-language/styles). For the sake of the exercise, we have already added a citation style file with the formatting for Nature in the exercise folder. To include the citation style file, you can add the following code to the YAML header: `csl: "nature.csl"`

[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_035_csl.png]]

* When using a different citation style/file, you will need to change the previous code to reflect that different file or filepath.

##### 4.3.2.3.3 Adding citations
With these steps takes, we can finally start adding citations to our text. To add a reference to the text, you can add the code `[@reference_name]` to your text blocks, where the "reference_name" should be replaced with the name under which your reference is stored in the bibliography file. For example, I will add the code `[@wickham_ggplot2_2016]` to the text, to reference the ggplot2 package reference material in the text. After doing so, there will now appear an (for the html output) interactive reference (displayed as a subscript 1, given that we are using the nature formatting style), which, when hovered over, shows the reference to Wickhams work. 

[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_036_citation.png]]

At this point, Quarto will automatically generate a reference list at the bottom of the page, containing the works that have been referenced in the document.

 [[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_037_references.png]]

Note also that this way of references with the "@" between the square brackets, is similar to how Quarto handles mentioning tables or figures. This is, because this notation is a specific case of the cross-referencing function in Quarto, that we will discuss in a next section.


##### 4.3.2.3.4 Further modifying citation and reference formatting
It is also possible to further change how citations will be displayed or behave in your documents. We will discuss a few of examples of these options below, but note that this list is not exhaustive. For a more extensive explanation on all the ways to modify citation behaviour, see [this list](https://quarto.org/docs/authoring/citations.html). The following examples can be added to the YAML header, to modify citation and reference behaviour:

* citation-location: You can use this option, to change whether the citations should be displayed at the bottom of your document `citation-location: document`, or on the right margin of the page `citation-location: margin`.
* citations-hover: With this option, you can enable (`citations-hover: true`) or disable (`citations-hover: false`) the option to have the full reference appear, if you hover over the citation. 
* citation-abbreviations: If you want to use abbreviated journal names, you can link the location of a JSON file with the abbreviation information in the YAML header, using the citations-abbreviations option.

### 4.3.3 Text and page formatting options
* In this section, we will discuss how to change the general page and text layout of the Quarto document.

#### 4.3.3.1 Changing page layout
* Although Quarto will automatically generate a good looking document, when using standard options, we may want to format the size and proportions of our output document. This pertains to the width of the main panel, and the margins (which can be sued for the sections, for references, etc). Customizing the format of your documents can be especially important, when preparing a presentation or report, where we want to ensure that the report is rightly proportioned and easy to read on specific screens or devices. Quarto offers some predefined formats, but it is also possible to fully customize the proportions used in the document.

##### 4.3.3.1.1 Option 1: Changing the page layout to a predefined format.
* To change the page layout, we can use the page-layout option in the YAML header of the document. We can use either `page-layout: article` and `page-layout: full` to change the proportions of our document. The "article" option is made to optimize the size of the main panel for reading, whereas the "full" option more flexibly adapts to the width of the current window. Note that in the case of the example exercises, nothing dramatically will change, as our margins are relatively small (with only the right margin being used for the contents of the document.

##### 4.3.3.1.1 Option 2: Manually defining the proportions of the document
* To manually change the proportions of our report, we can set the width of each section. Specifically, we can set the following options:
  * `sidebar-width`: define the width of the sidebar, that can show the contents of your document/report.
  * `body-width`:  Set the width of the main text panel
  * `margin-width`: Set how wide the margins of your document are.
  * `gutter-width`: Set how wide the gutter (space between the different parts of your document, for example between the main body and sidebar) should be.

* For example, we can set these options with the following code:
```
format: 
  html:
    grid: 
      sidebar-width: 350px
      body-width: 800px
      margin-width: 250px
      gutter-width: 1.5em
```

#### 4.3.3.2 Changing fonts and text formatting
* We can customize our Quarto documents, by changing the fonts that our texts are rendered in. This includes not only the font type itself, but also the colour of the text, and font size. To change the font and text, we can specify the following commands, under the format options in the YAML header. Note that the exact location of the commands, may depend on the output format for your document (e.g. these commands need to be specified differently, if you render as a html with knitr, versus when you render as a pdf with latex). For example, in the code below, we show an example on how to format the font and text in a html report. The following options can be adjusted to change your font and text formatting:

  * mainfont: with this option, we can change the main font in our document. For example: `mainfont: Calibri`
  * monofont: with this option, we can change the monospace font in our document. For example: `monofont: Roboto`
  * fontsize: We can change the size of the font used for our texts. For example: `fontsize: 16pt`
  * fontcolor: We can change the color of our texts, by specifying either a named color, or a hex code. For example: `fontcolor: "#006400"` can be used to colour the text dark green.

```
format: 
  html:
    mainfont: Calibri
    monofont: Roboto
    fontsize: 16pt
    fontcolor: "#006400"
```

#### 4.3.3.3 Changing other visual elements and custom css themes
* Aside from these examples shown above, there are many more options we can change. We will not cover all in detail, but we will provide some examples of the elements you can change. For example, we can change the colours of specific types of texts (e.g. `$link-color`, change the background colour (`$body-bg`), change the size of specific headers (e.g. `$h3-font-size`), or change the header banner (`title-block-banner`).

* Additionally, you can create a custom .css formatting file, in which you specify as many visual aspects for your reports as you wish. You can then simply refer to this file, by adding the code `theme: custom.css` or `css: custom.css` to your YAML header, where custom.css is the location of your css file. For an extended reference for css formatting, see [this link](https://www.w3schools.com/css/css_syntax.ASP).

* For an extended list of all visual formatting, for the different output types of Quarto documents, see [the Quarto reference materials](https://quarto.org/docs/guide/).


### 4.3.4 Figure and table formatting options

#### 4.3.4.1 Setting global image options
* Quarto allows us to define a set of options, that will influence the way that images are displayed in our reports. These settings are then applied to any ggplot figures (for R) or matplotlib figures (for Python), that we create in our document. Although we can also in each code cell (with some exceptions for the image dimension in Python) or for each graph/image can define these options, generally it can be very convenient, to predefine your image options. This both saves you time (that you would otherwise need to define these options for each image), and allows you to easily update and homogenize your formatting for images, by changing a single line in your document. The following options can be set for images in quarto:

  * fig-width: The width in which images should be displayed, for example, `fig-width: 350px` will set image width to 350 pixels.
  * fig-height: The height in which images should be displayed, for example, `fig-height: 4in` will set image height to 4 inches.
  * fig-format: The output/file format, in which images should be created, such as pdf, png, svg, etc. For example, `fig-format: svg` will ensure images are created as svg files.
  * fig-dpi: Determines the image resolution, expressed in dots per inch. For example `fig-dpi: 250` will set the resolution to 250 dots per inch.
  * fig-asp: The aspect ratio of the image. For example, `fig-asp: 1` will ensure images are square. Note that, when using this option, only one of the fig-width or fig-height options should be set, as the other one will be calculated. Say that we defined fig-width as 500 pixels, and fig-asp as 0.5, the height will be calculated as fig-width*fig-asp, which equals 500 pixels * 0.5 = 250 pixels. This aspect ratio option can only be used, when using knitr as a renderer (i.e., in most cases when working with R).

#### 4.3.4.2 Table rendering
* Quarto has access to different methods/packages, that can be used to render tables. We can define in our YAML header, what the default method for rendering tables should be. This can be done, using the code `df-print: xxx`, where the xxx should be replaced by your preferred method. The following methods are available for rendering tables:

1. `df-print: default`: Use the default S3 method for the data frame. 
1. `df-print: kable`: Markdown table using the knitr::kable() function.
1. `df-print: tibble`: Plain text table using the tibble package.
1. `df-print: paged`: HTML table with paging for row and column overflow.

### 4.3.5 Global options for code blocks
* In a previous section of this chapter, we discussed how we can define options to code blocks, to change the output for that code block. For example, we discussed how we can add something like `#| echo: false` to the top of the code block, to prevent the code from being printed in the report. We can, however, also change these options globally, to alter how code blocks standardly behave in our Quarto document. This can be done, by specifying these same options that we saw before (e.g. warning, error, output, echo), under an execute option in the YAML header of our quarto document. For example, say that we want to change our documents, so that  we suppress warnings and errors, prevent code from being included, but output to be printed, we can do that, by adding the following code to our YAML header:

```
execute:
  warning: false
  error: false
  echo: false
  output: true
```

* Note that with this command, we changed the standard behaviour, but you can still override these options for individual code cells, by changing the options in the top of the code cells.

### 4.3.6 Quarto rendering options
* A final type of YAML-header options that we'll discuss is the options to change how your Quarto document is rendered. Some of these options you already briefly saw, when we discussed how to create a first Quarto document. When creating the documents using Rstudio, you had to select knitr as a rendered, whereas when creating a Quarto document for Python using Visual Studio Code, you were told to add the code `jupyter: python3`. These options are used during the rendering process, to inform Quarto how the code cells need to be interpreted. There are, however, some other options you may want to specify to change the rendering of your documents.

#### 4.3.6.1: Output file settings
* If you want to automatically save your report, after rendering the document, you can specify in the YAML header, how/where it should be saved. This can be done by setting two options in the YAML header.

  * output-file: With this option, you can set the name of the file, for example: `output-file = example_report`.
  * output-ext: With this option, you can define the extension of the output document, for example `output-ext: html`

#### 4.3.6.2: Input file settings
* template: You can also define an input file, if you want to use a document as a template. This can be especially useful, if you are working on multiple reports, that you want to have the same formatting. In this case, you can make any changes to the formatting in your template file, and then simply for your other reports, read the template file as input. To use a template input, you can add the following code to your YAML-header: `template: template_file_location`, where template_file_location should be replaced with the path to your template file.
* resource-path: Additionally, you can define a location where your resources (for example datafile, images, etc), are stored. This can be done by adding the code `resource-path: location_of_input_folder/` to your YAML header, where location_of_input_folder/ should be replaced with the path to your folder containing the input files.

#### 4.3.6.3 Other options
* Finally, you can change some more specific options, such as options on whether files from intermediate rendering steps (e.g. markdown files, latex files) should be kept, to change the behaviour of the ipython and plotly modules, etc. Unless you have some specific needs for these files or to change that behaviour, it is unlikely that you'll need to change these options. However, if you want or need to change more of these options, we refer you to the Quarto reference page [here](https://quarto.org/docs/reference/).
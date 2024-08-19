
# Introduction to Quarto
Authors: Felix Moerman, Nils Ratnaweera, Nicole Krüger, Andreas Fürholz

## 1.1 Overview
In these training materials, we'll give you an introduction to Quarto as a tool for creating reports and presentations, using your own statistical analyses and data visualizations. The materials are prepared in a manner that you should be able to use them as self-learning materials. Upon request, we can however organize a training event for you and your team, where we'll provide an interactive training session, where you can work along to learn on how to create Quarto documents. To set up a training event, you can contact ZHAW Services Researchdata using [this e-mail address](mailto:researchdata@zhaw.ch).

## 1.2 What is Quarto
* Quarto is a tool/package, that can be used to create reports, presentations, articles, dashboards, etc.
* You can use Quarto to combine your data, statistical analyses, and data visualizations with text snippets, to create visually appealing html, pdf, or word documents.
* To create these documents, Quarto combines code snippets (using Python code, R code, Latex code) with text snippets (markdown). It can therefore be easily used with your preferred data analysis language.
* As Quarto documents are text-based, they can easily be version controlled, allowing you to easily create different versions of your reports/documents/dashboards, to collaborate on reports with multiple people, and easily update visualizations and data in your report, with little effort.
* Quarto documents can be highly customized, to create a final report or document, that is visually changed to your needs.
* To learn more about Quarto, you can visit their website [here](https://quarto.org/).

## 1.3 Prerequisite knowledge
* To create Quarto reports using your own data, at least a basic understanding of one statistical programming language would be required (R/Python). * If you do not yet have any experience with these languages, know that the ZHAW organizes free courses on R and Python in the internal continuing education program (internes Fortbildungs Programm). You can find more details on this courses on servicedesk (links for [R](https://servicedesk.zhaw.ch/tas/public/ssp/content/detail/service?unid=b12fe2b3715f4e04aba03b737ab36baa) and for [Python](https://servicedesk.zhaw.ch/tas/public/ssp/content/detail/knowledgeitem?unid=005282fe238144e782a9d6b056260d44).)
* To get the most out of Quarto, it is recommended to have a basic understanding of version controlling using Git and Github/Gitlab. It is however possible to run your Quarto files only locally. ZHAW Services Researchdata has prepared training materials for version controlling [here](https://github.com/ZHAW-Services-Research-Data/ZSF-Github-Manual/wiki). 
* As text snippets in Quarto are based on markdown, it is useful to have a basis on markdown code. We have, however, prepared an introduction to the most important html commands in these training materials. If you do already know how to use markdown code, you can skip that chapter.

## 1.4 How does Quarto work?
Before we start getting into learning about markdown, and how to create Quarto files, it can help to understand how a Quarto file is structured, and how it is in the background processed, to create your reports and documents. 

### 1.4.1 Quarto file structure
All Quarto files are essentially constructed from three elements:
1. The YAML header
1. Code blocks (R, Python)
1. Text blocks (markdown)

We will discuss in detail how to use these different elements in the later chapters of these materials. It is, however, important to understand in advance how Quarto files are constructed from these elements.

#### 1.4.1.1 The YAML header
In the YAML header, the general options are defined for the Quarto document. This includes, for example, the title and authors of the document, as well as formatting and rendering settings, such as the fontsize, colour themes, preferred output document type (e.g. html or word file). Each Quarto document should start with this YAML header at the top of the document. The YAML header can be pretty simple, as most of the settings are optional, but to really make the document your own, you may want to adjust some of the options here.

#### 1.4.1.2 Code blocks
The code blocks contain any programming code, of the language you are working with (R, Python). These code blocks can be used to read in and process data, perform statistical analyses, create and display graphs, etc. You can add any number of code blocks to a single Quarto file. Usually, you will want to alternate between code blocks and text blocks, so you can use the code blocks to perform your analyses and create output figures, and use the interspersing text blocks to explain your steps, and create context for the code, so the readers can understand what you are doing.

#### 1.4.1.3 Text Blocks
In the text blocks, you can add the formatted markdown text. Just as for the code blocks, you can have any number of text blocks in your Quarto document.

### 1.4.2 How are Quarto files processed
For your Quarto document to be converted into the final document, it goes through a number of processing steps. You can see an overview of this process below, but we'll explain the different steps in more detail as well.

[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_003_Process.png]]

1. First, the user creates a Quarto (.qmd) file, that contains the general formatting options (YAML header), as well as any code blocks, and text blocks that you wish to include.
1. Next, all of the code blocks are processed by the interpreter that is specific for the programming language you are using. In case of Python, this is the Jupyter interpreter, and in case of R, this is the knitr package. During this step, all code is processed, interpreted, and output (such as tables, graphs, text versions of code output) are generated.
1. This output from the interpreted code blocks is then passed on together with the text blocks, to create a traditional markdown (.md) document.
1. Finally, this markdown document is passed on to Pandoc, a document conversion package, that can take the markdown code, and turn it into a number of different output types. Pandoc then converts the markdown file into an output format, conform to the format specified by the user in the original Quarto document, taking into account and formatting options that have been specified in the YAML header.
1. Finally, the output document is returned and saved in the working folder. This can be, for example, an output html document, a word file, or a pdf file.



## Table of contents
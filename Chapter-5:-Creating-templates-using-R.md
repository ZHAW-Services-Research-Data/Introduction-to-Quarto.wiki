# Creating shiny templates

In this chapter, we'll go through three exercises to create Quarto templates using R/Rstudio. The templates are also stored in this Github repository, should you immediately want to start your own projects using a pre-made template. However, to get to know Quarto a bit better, it can be a useful exercise to go through the creation of the template, to understand what the code does. Additionally, we strongly recommend you to deviate from the instructions, or adapt the template, to make a version that covers your own needs. In the end, the best outcome of these exercises is that you end up with a template that is well suited for your own projects. During this chapter, we will discuss the creation of 3 templates:

* A template for an HTML report
* A template for a powerpoint presentation
* A template for a shiny app.

Note that the materials covered in this chapter are identical to those in Chapter 7, with the only difference being, that the exercises there are based on Python, rather than R. We recommend starting by downloading [this folder](https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/tree/main/Templates/R-templates), which contains the pre-made templates, along with any files you would need (e.g. images, bibliography files, style files).

## 5.1 A template for HTML reports
### 5.1.1 Creating your Quarto file

* Start by creating a new Quarto document in Rstudio, and select Quarto Document.
  * Add a title and Author in the file creation
  * select HTML as the output option
  * Make sure knitr is selected as the Engine
  * Then click on Create to generate your Quarto file
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Rtemplate_001.png]]
* Save the file in a folder where you will store your templates. In this case, store it in the folder with the additional files you will need [(this folder)](https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/tree/main/Templates/R-templates)

### 5.1.2  YAML header settings
* First, we will add some more metadata to the YAML header:
  * Add a date and a date format in the header. For the example, we can add the current date (automatically on saving the file, the current date is used and updated, in the DD-MM-YYYY format.

```
date: last-modified
date-format: "DD-MM-YYYY"
```

  * Add an abstract to you report, by adding the code `abstract: "Your abstract text comes here"`.
* Next, we will change some of the visual aspects of the html report:
  * We can change the theme, by specifying one of the themes found on [this page](https://quarto.org/docs/output-formats/html-themes.html). For example, we can specify the Cosmo theme by adding `theme: cosmo` to the YAML header.
  * We can also add numbers to our headers, by adding the `number-sections: true` code to our header.
  * For the other visual aspects, we need to specify the options under the format and html part of the header. Change the code `format: html` to
 
```
format:
  html:
```

* Now, you can add the other options indented four spaces under the html option.
    * We can change the fontcolor by specifying either a predefined color or by specifying a hex code. For example, we can change the text to Pantone with the code `fontcolor: "#29588C"`
    * We then can also change the font by specifying the mainfont and monofont options. Note that you can only use fonts, that are installed on your device. For example, we can add the `mainfont: Calibri` and `monofont: Calibri` code.
    * Then, we will also enable smooth scrolling, by adding the code `smooth-scroll: true`
* Next, we can add some more elements to our report.
  * We can add a title block, by adding the code `title-block-banner:  "darkgrey"` to the header. In this example, we specified that we want the banner to have a dark grey colour, but you can change this to any colour you want.
  * We can add a bibliography to our report, by specifying the location of a bibliography (e.g. .bib file), and a csl file. For the example, we've used the same files as previously in the materials, but if you download the templates folder [here](https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/tree/main/Templates/R-templates), all files you need will already be present. If your template is stored in a downloaded version, you can add the bibliography, by adding the following code:

```
bibliography: "example_bibtex.bib"
csl: "nature.csl"
```

  * We can also add a table of contents, by setting the toc option to true. Additionally, we can specify that we want the table of contents on the left side of the screen, and we can specify a name for the table of contents. These options again need to be specified indented four spaces under the html option of the header. To do so, add the following code:

```
    toc: true
    toc-location: left
    toc-title: "Table of Contents"
```

* Finally, we want to also add a logo of the ZHAW to the header of the report. This is a bit more complicated, but it can be done by creating a .css file, where some visual options for the header are defined, and where the location of the image is specified. We have pre-created such a file for you to use, and this file (as well as the logo image) should be present if you downloaded the folder from this repository. We can tell quarto to use this file, by specifying the location of the css file with the following code: `css: styles.css`.

* Now, all elements of your header should be present, and it should look something like this (don't worry, if the exact order of all options is not entirely the same is in this example, as long as everything is present, and correctly indented.

```
title: "HTML Report Template"
author: "Felix Moerman"
date: last-modified
date-format: "DD-MM-YYYY"
title-block-banner:  "darkgrey"
format: 
  html:
    toc: true
    toc-location: left
    toc-title: "Table of Contents"
    smooth-scroll: true
    fontcolor: "#29588C"
    mainfont: Calibri
    monofont: Calibri
theme: cosmo
editor: visual
number-sections: true
css: styles.css
bibliography: "example_bibtex.bib"
csl: "nature.csl"
abstract: "This template is a quick start for making an HTML report. It includes some basic formatting and visual aspects, as well as an abstract, a table of contents, a bibliography, some graphs, and several code and text blocks. This template is meant as a starting point to either create your own report, or even better your own template, adapted to your needs and tastes, to use in the future."
```

### 5.1.3 Adding content to the report
Now that the base of the template is created, you can start adding content to it, as described in the previous chapters. If you downloaded the example template from the repository, you'll note that there are already some examples in there, on reading in data, visualizing data and adding plots to the report.

## 5.2 A template for powerpoint presentations
### 5.2.1 Creating your Quarto file
* To create a Quarto file for making powerpoint presentations, go to new file, and select Quarto presentation.
  * Specify an author and a title
  * Select PowerPoint as the output option
  * Ensure the engine is set to Knitr
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Rtemplate_001.png]]
* Save the file in a folder where you will store your templates. In this case, store it in the folder with the additional files you will need [(this folder)](https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/tree/main/Templates/R-templates)

### 5.2.2 Specifying the YAML header options
* Although we can specify many options for the formatting manually, or using .css files, a major advantage of using Quarto here is that we can use existing presentations or template powerpoint files, to format our new presentation.
  * This can be done by specifying a reference-doc file, to use as the formatting template. To do this, change the `format: pptx` code to:
```
format: 
  pptx:
    reference-doc: "example_ppt.pptx"
```
  * Note that you need to adapt the filename (example_ppt.pptx), if you used your own formatting template file.
  * For this exercise, we provided an example file as the template, but we highly recommend that you get a file from your institute, with a template for the corporate design. This can ensure that your presentations automatically conform to your institutes style guide.
* Next, we will again specify the date and add a bibliography to our file, by adding the following code to the YAML header:
```
date: last-modified
date-format: "DD-MM-YYYY"
bibliography: "example_bibtex.bib"
csl: "nature.csl"
```
* With these simply steps, we have set the basic settings for creating a presentation.
* Note however, that contrary to the html reports, you will need to manually save your output presentation, whenever you render your Quarto file.

### 5.2.3 Adding content
* With this example repository created, you can start adding content to your presentation. Adding content works very similar as in other types of reports, but there are a couple of differences you should be aware of.
  * While using headers (using the hashtag, e.g. `##`) also creates new sections, in the powerpoint format, those new sections will represent new slides, with the name of the header being the title of your slide.
  * Lists (non-numbered lists using for example `-  ` or numbered lists using `1. `), will be displayed as bullet points.
    * You can globally define whether bullets should be incremental or not across slides, or also contain individual parts of the bullets to indicate whether this specific part of the bullets should be incremental or not. For more information, see [this link](https://quarto.org/docs/presentations/powerpoint.html#incremental-lists). For example, with the following code, we can make lists globally non-incremental, but make a specific list incremental:
```
title: "My Presentation"
format:
  pptx:
    incremental: false
## Slide 1
::: {.incremental}

1. Bullet 1
1. Drink wine

:::
```
* We can add background images to our slides, by specifying the image location in our header, for example, the code `## Background images {background-image="images/ZHAW_Logo.png"}` will create a slide with the ZHAW logo (stored in the template folder), as a background.
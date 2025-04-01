# Creating Quarto templates with R code

In this chapter, we'll go through three exercises to create Quarto templates using Python and Visual Studio Code. The templates are also stored in this Github repository, should you immediately want to start your own projects using a premade template. However, to get to know Quarto a bit better, it can be a useful exercise to go through the creation of the template, to understand what the code does. Additionally, we strongly recommend you to deviate from the instructions, or adapt the template, to make a version that covers your own needs. In the end, the best outcome of these exercises is that you end up with a template that is well suited for your own projects. During this chapter, we will discuss the creation of 3 templates:

* A template for an HTML report
* A template for a powerpoint presentation
* A template for a shiny app.

Note that the materials covered in this chapter are identical to those in Chapter 5, with the only difference being, that the exercises there are based on R, rather than Python. We recommend starting by downloading [this folder](https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/tree/main/Templates/Python-templates), which contains the premade templates, along with any files you would need (e.g. images, bibliography files, style files). You can also use [this link](https://download-directory.github.io/?url=https%3A%2F%2Fgithub.com%2FZHAW-Services-Research-Data%2FIntroduction-to-Quarto%2Ftree%2Fmain%2FTemplates%2FPython-templates), to immediately start a download of a zip file for this folder.

## 6.1 A template for HTML reports
### 6.1.1 Creating your Quarto file

* Start by creating a new file in Visual Studio Code, and select Quarto Document.
  * Note that, unlike for the R-version, where you can automatically select the renderer, here you will need to add it manually. To do so, add the code `jupyter: python3` to the YAML header.
    * Here, you need to enter the version of Python you are using. In all likelihood, this will be python3, but in doubt, you can check the version by running the code `python --version` in your terminal or PowerShell
  * Add a title and Author, by using the following code to the YAML header: 
```
title: "Your title comes here"
author: "Your name comes here"
```
  * select HTML as the output option, by adding the code `format: html` to the YAML header
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Pythontemplate_001.png]]
* Save the file in a folder where you will store your templates. In this case, store it in the folder with the additional files you will need [(this folder)](https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/tree/main/Templates/Python-templates)

### 6.1.2  YAML header settings
* First, we will add some more metadata to the YAML header:
  * Add a date and a date format in the header. For the example, we can add the current date (automatically on saving the file, the current date is used and updated), in the DD-MM-YYYY format.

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
  * We can add a bibliography to our report, by specifying the location of a bibliography (e.g. .bib file), and a csl file. For the example, we've used the same files as previously in the materials, but if you download the templates folder [here](https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/tree/main/Templates/Python-templates), all files you need will already be present. If your template is stored in a downloaded version, you can add the bibliography, by adding the following code:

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
jupyter: python3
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

### 6.1.3 Adding content to the report
Now that the base of the template is created, you can start adding content to it, as described in the previous chapters. If you downloaded the example template from the repository, you'll note that there are already some examples in there, on reading in data, visualizing data and adding plots to the report.

## 6.2 A template for powerpoint presentations
### 6.2.1 Creating your Quarto file
* Start by creating a new file in Visual Studio Code, and select Quarto Document.
  * Note that, unlike for the R-version, where you can automatically select the renderer, here you will need to add it manually. To do so, add the code `jupyter: python3` to the YAML header.
    * Here, you need to enter the version of Python you are using. In all likelihood, this will be python3, but in doubt, you can check the version by running the code `python --version` in your terminal or PowerShell
  * Add a title and Author, by using the following code to the YAML header: 
```
title: "Your title comes here"
author: "Your name comes here"
```
  * select HTML as the output option, by adding the code `format: pptx` to the YAML header

[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Pythontemplate_001.png]]
* Save the file in a folder where you will store your templates. In this case, store it in the folder with the additional files you will need [(this folder)](https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/tree/main/Templates/Python-templates)

### 6.2.2 Specifying the YAML header options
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

### 6.2.3 Adding content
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
1. Bullet 2

:::
```
* We can add background images to our slides, by specifying the image location in our header, for example, the code `## Background images {background-image="images/ZHAW_Logo.png"}` will create a slide with the ZHAW logo (stored in the template folder), as a background.

## 6.3 A template for shiny apps
As a last example, we'll use Quarto to make a shiny-app.

### 6.3.1 Creating your Quarto file
* Start by creating a new file in Visual Studio Code, and select Quarto Document.
  * Note that, unlike for the R-version, where you can automatically select the renderer, here you will need to add it manually. To do so, add the code `jupyter: python3` to the YAML header.
    * Here, you need to enter the version of Python you are using. In all likelihood, this will be python3, but in doubt, you can check the version by running the code `python --version` in your terminal or PowerShell
  * Specify that the document is a shiny app, by adding the code `server: shiny` to the YAML header
  * Add a title and Author, by using the following code to the YAML header: 
```
title: "Your title comes here"
author: "Your name comes here"
```
  * select HTML as the output option, by adding the code `format: html` to the YAML header
* Save the file in a folder where you will store your templates. In this case, store it in the folder with the additional files you will need [(this folder)](https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/tree/main/Templates/Python-templates)

[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Pythontemplate_001.png]]

### 6.3.2 Specifying the YAML header options
* First, we will again add the other metadata to the YAML header.
  * Specify the date as the current date, by adding the code `date: last-modified`. You can also specify the date format with `date-format: "DD-MM-YYYY"`
  * Add an abstract to your header (remember, you can add an abstract with the option `abstract: "Abstract text comes here`
* Next, we'll change some visual aspects of the shiny app
  * We can add a banner to the title section, with the same code we used for the html report: `title-block-banner:  "darkgrey"`
  * We can set a theme for the shiny app. For example, the code `theme: cosmo` will apply the Cosmo theme on the app. For more information on themes, see [this page](https://quarto.org/docs/output-formats/html-themes.html). For example, we can specify the Cosmo theme by adding `theme: cosmo` to the YAML header.
* The remaining visual options we'll change, need to be changed in the format section of the header. Change the code `format: html` to
```
format: 
  html:
```
  * Then, we can change the color of the text and the font, by specifying these options under the html: tag, indented by four spaces:
```
format: 
  html:
    fontcolor: "#29588C"
    mainfont: Calibri
    monofont: Calibri
```
  * Additionally, we can enable smooth scrolling, by adding the code `    smooth-scroll: true` under the html: option
* Next, we'll add some elements to our shiny app
  * We can add a bibliography by referencing the location of both a bibliography file (e.g. .bib file), and a citation style file. Not that if you downloaded the template folder, examples for both should be present. For these files in the example folder, you can enable the bibliography by adding the code `bibliography: "example_bibtex.bib"` and `csl: "nature.csl"` to the YAML header.
  * We can add numbers to our sections, by adding the option `number-sections: true` to the YAML header.
  * Finally, we can add a table of contents, by adding the following code, indented four spaces under the html: option:
```
    toc: true
    toc-location: left
    toc-title: "Table of Contents"
```
  * Note that we also format the table of contents, by specifying its location and the title for the table of contents.
* Now, the header should be ready, and should look more or less like this:
```
title: "Shiny template"
author: "Felix Moerman"
jupyter: python3
format: 
  html:
    toc: true
    toc-location: left
    toc-title: "Table of Contents"
    smooth-scroll: true
    fontcolor: "#29588C"
    mainfont: Calibri
    monofont: Calibri
server: shiny
date: last-modified
date-format: "DD-MM-YYYY"
title-block-banner:  "darkgrey"
theme: cosmo
editor: visual
number-sections: true
bibliography: "example_bibtex.bib"
csl: "nature.csl"
abstract: "This template is a quick start for making a shiny app. It includes some basic formatting and visual aspects, as well as an abstract, a table of contents, a bibliography, some graphs, and several code and text blocks. This template is meant as a starting point to either create your own report, or even better your own template, adapted to your needs and tastes, to use in the future."
```

### 6.3.3 Adding content
* Content in shiny templates typically consists of three elements:
1. Input elements, that are used to query the user for information
1. Reactive data, that responds (for examples is filtered), based on these inputs, as well as the interactive plots
1. Output elements, such as tables or graphs that we created as reactive elements

* Additionally, we can specify other aspects, such as creating other panels like a title panel, and creating sections in our report. We will in the next sections briefly discuss how to add these different elements, but we will not go into deep detail, on how the shiny package works in the background. Should you need more information on this topic, we refer you to the shiny reference page, [here](https://shiny.posit.co/getstarted.html)
* For the content in this example, we used data from the Swiss Federal Statistical Office, showing information on the (demographics of) students in Swiss Higher Education Institutions. The data can be downloaded [from this link](https://dam-api.bfs.admin.ch/hub/api/dam/assets/31826380/master).

#### 6.3.3.1 Input elements
* To add input elements, we can create a code block, where we need to specify the following information:
1. The location (i.e. panel), where the input element should be displayed
1. The input element details (type of input, associated variable and choices, etc)
* For example, we can create a drop-down selection button in the side panel, with the following code:
```
#| panel: sidebar
ui.input_selectize(
  "SEX",
  "SEX",
  ["All", "1", "2"],
  selected = "All"
)
```

#### 6.3.3.2 Reactive data
* To create reactive data, or other reactive elements, we can create a code block, where we again need to specify two things. 
1. First, we need to indicate that this is a server element, meaning that it is something that needs to respond to the inputs in the background. 
1. Then, we can add the code of our reactive element itself.
* In the example below, you can see the code for a dataset, that filters based on the input users provide with the button we defined above:
```
#| context: server
# Load the necessary packages
import pandas as pd
import seaborn as sns
import io
import requests
import matplotlib.pyplot as plt
from shiny.express import input, render, ui
from shiny import reactive
#| context: server
# Load the data
url = "https://dam-api.bfs.admin.ch/hub/api/dam/assets/31826380/master"
s = requests.get(url).content
students = pd.read_csv(io.StringIO(s.decode('utf-8')))

# Summarize the data
students_sum = (students.groupby(['PERIOD', 'UNI', 'SEX'], as_index=False)
                .agg(TOTAL_STUDENTS=('VALUE', 'sum'))
                .assign(SEX=lambda df: df['SEX'].astype('category')))

#Convert the variables to string type
students_sum["UNI"] = students_sum["UNI"].astype(str)
students_sum["SEX"] = students_sum["SEX"].astype(str)
```
* Or as a second example, here is an example where a reactive figure is being created:
```
def plot_func(inp_s):

  if inp_s == "All":
    plotdata = students_sum
  else:
    plotdata = students_sum[students_sum['SEX'] == inp_s]
  # Create the plot
  plt.figure(figsize=(10, 6))  # Adjust the figure size if necessary

  # Plot with seaborn
  sns.lineplot(data=plotdata, 
              x='PERIOD', 
              y='TOTAL_STUDENTS', 
              hue='UNI', 
              style='SEX', 
              markers=True, 
              dashes=False)

  # Customize the plot using matplotlib
  plt.title('Number of students in Swiss universities of applied sciences')
  plt.xlabel('Year')
  plt.ylabel('Number of students')

  # Rotate x-axis labels
  plt.xticks(rotation=90, ha='right')
```

```
@render.plot
def studentplot():
  plot_func(input.SEX())
```

#### 6.3.3.3 Output elements
* Finally, for our output elements, we once again need to specify two things.
1. The location where the output element should be displayed
1. The output element (e.g. previously created table, graph, ...)
* The code below shows an example of how to add the plot we created with the code above to the shiny app:
```
#| context: server
#| panel: fill
plotOutput('studentPlot')
```

#### 6.3.3.4 Other elements
* Can create additional panels, if we want to, for example, add more interactive graphs, more sections, or more visual elements.
* For example, we can create a title panel, where we display the ZHAW logo, with the following code:
```
#| titlepanel: true
ui.img(src="ZHAW_Logo.png", width="200px", height="200px")
```

## 6.4 More templates
This concludes the example templates provided with these materials. We again encourage you to create your own templates for your team/research group, as having a good template with all formatting and options predefined, can aid you in afterwards more easily making slides, reports, etc, in a reproducible and homogenized way. Should you have additional queries or support with the creation of templates, you can contact ZHAW Services Researchdata via [this email address](mailto:researchdata@zhaw.ch)
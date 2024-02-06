# Page setup and guidelines.
For this workshop, we'll be following the formatting style guidelines for Nature-family journals. 
This is detailed [here](https://www.nature.com/nature/for-authors/formatting-guide) and [here.](https://www.nature.com/nature/for-authors/final-submission)


***

### Some brief guidance for figure preparation:

* "Lettering in figures (labelling of axes and so on) should be in lower-case type, with the first letter capitalized and no full stop."

* "Layering type directly over shaded or textured areas and using reversed type (white lettering on a coloured background) should be avoided where possible."

*  Line weights and strokes should be set between 0.25 and 1 pt at the final size (lines thinner than 0.25 pt may vanish in print). Do not rasterize or outline these lines if possible.

* We recommend supplying your artwork in the RGB colour spectrum.

* Separate panels in multi-part figures should each be labelled with 8 pt bold, upright (not italic) a, b, c. Maximum text size for all other text should be 7 pt; minimum text size should be 5 pt. 

***For guidance, Nature's standard figure sizes are 89 mm wide (single column) and 183 mm wide (double column). 
The full depth of a Nature page is 247 mm. 
Figures can also be a column-and-a-half where necessary (120–136 mm).***


***
<img width="1509" alt="image" src="https://github.com/mulqueenr/2024_DataViz_GCCWorkshop/assets/11904770/b6de0101-fd48-48b0-9b50-595362b5ee62">


* Select "New File"
* Change measurements to millimeters.
* Change Width to 183 mm (double column).
* Change Height to 247 mm (full depth).

***

# Blocking out panels for our first figure.
In this example, we are making a first figure for a 10X Genomics single-cell multiome data set in breast cancer. We will split this figure into multiple panels to orient our readers to our general study design, and then to describe our data. Think about what you have seen in similar studies, which figures were successful in conveying the early findings in the study, which ended up more confusing?

I generally find it easy to read Fig 1s for single-cell datasets that have the following:
* A schematic of the study design.
* A table or plot showing the number of samples/cells generated in the study.
* A plot delineating cell type/state in single-cell data.
* A dimensionality reduction to get a sense of how clean the cell type/state delineations are.

First lets block out some space for each panel. Using the rectangle tool on the toolbar, drag out a space for our schematic. Remember this page is roughly to scale with what will be printed.


<img src="https://github.com/mulqueenr/2024_DataViz_GCCWorkshop/gifs/panel_blocking.mp4"/>


***

# Panel A: Making the cartoon schematic.
* Image tracing
* Object vs. Direct selection.
* Sourcing images from the web or copying them to fit our style.
* Grouping elements for easier manipulation.
* Clear language in our schematic.

# Panel B: Fitting in a UMAP and making a key.
* Cleaning PDF input.
* Resizing vectorized data while maintaining integrity.
* Coloring points to fit our color scheme.
* Sampling with the eye dropper tool to make a key.

# Panel C: Heatmap/Clustered Dot Plot.
* Cleaning up another PDF.
* Resizing the font for legibility.
* Maintaining the color ramp and sizing key. 

# Panel D: Genome Coverage Plot.

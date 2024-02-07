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
<img width="1509" alt="image" src="/assets/11904770/b6de0101-fd48-48b0-9b50-595362b5ee62">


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

<img src="https://github.com/mulqueenr/2024_DataViz_GCCWorkshop/blob/main/gifs/panel_blocking.gif">

***

# Panel A: Making the cartoon schematic.

## Let's start with a tube! 


***
Drag and drop /Illustrator_PanelA/eppendorf.svg onto our Illustrator document to open the vectorized image.
Hold up! The measurements on that tube are funky. Lets correct those while learning about the object (V) vs. direct (A) selection tools.
First let's get familiar with the object and direct selection tools on this vectorized image. With ***object selection (V)*** With ***direct selection (A)*** we can pick a specific point that can be manipulated. 

<img src="https://github.com/mulqueenr/2024_DataViz_GCCWorkshop/blob/main/gifs/tube1.gif">

We'll use the direct selection to remove the wrong measurements.

<img src="https://github.com/mulqueenr/2024_DataViz_GCCWorkshop/blob/main/gifs/tube2.gif">

Now let's copy and paste the text and move them to roughly the right spots. Then we can manipulate the text to the correct measurements. We can then use the align panel to center them, down the central line.

<img src="https://github.com/mulqueenr/2024_DataViz_GCCWorkshop/blob/main/gifs/tube3.gif">

Finally, we can use the object selection (V) on all the text, and then change the color of it from black to blue to match the colors. To do this, we will use the eyedropper tool (I). And finally select everything and group them all together so a single object selection will grab it all. To do this select everything, right click, and select group (or just press CMD+A, CMD+G).

<img src="https://github.com/mulqueenr/2024_DataViz_GCCWorkshop/blob/main/gifs/tube4.gif">

Copy and paste the full tube into our Fig1 Panels. Now let's start to arrange our Fig 1a schematic. Shrink that tube down by dragging on a corner from the group bounding box. Note, if you hold shift, it will maintain the relative object width and height so it won't squish.

***

## Let's make some tissue!
Okay now we are going to learn about image tracing. This is an automated way to take a flat image, like a jpeg and vectorize it. It will be useful for us in that we can use this to move cells around to be aesthetically pleasing in our cartoon, and to recolor them easily.

Drag and drop /Illustrator_PanelA/tissue.png onto the Fig1 file. Woah its a bit of a big one! Let's first resize it down with the drag from the bounding box again. You may notice that it has a blue X intersecting the bounding box, that is because the file is "linked" in Illustrator rather than embedded. So first let's embed it by clicking "Embed" on the top toolbar.

<img src="https://github.com/mulqueenr/2024_DataViz_GCCWorkshop/blob/main/gifs/tissue1.gif">


Now that we are committed, lets play around with image tracing. You may see "image trace" directly under the image when selected, but we'll want more control than the defaults. 

So lets go to Window (on the top of the screen) > Image Trace. This will pop out a window with some more controls. Play around with the settings a bit, by clicking "Preview" box on the bottom of the window it will show you what the image trace will look like. 

<img src="https://github.com/mulqueenr/2024_DataViz_GCCWorkshop/blob/main/gifs/tissue2.gif">

I ended up using:
* Low Color
* Mode: Color
* Palette: Limited
* Colors: 16
* Advanced Paths: 25%
* Advanced Corners: 25%
* Advanced Noise: 15 px
* Ignore color (use eyedropper to select background color)

And then press "Expand" on the top toolbar. And now we have our cells all separated, vectorized and ready to color!

***

## Now let's use Image Trace on our other images to add to the panel.
These data were generated by splitting a tissue section and performing the 10X Multiome kit and bulk whole genome sequencing on the same samples. To illustrate this, we'll use a flow through showing the split.

Let's arrange /Illustrator_PanelA/transcription.png /Illustrator_PanelA/wholegenome.png and /Illustrator_PanelA/10x_multiome.png around panel A using what we've learned with Image Trace, and moving objects.

<img src="https://github.com/mulqueenr/2024_DataViz_GCCWorkshop/blob/main/gifs/PanelA_layout.png">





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

# Panel D: Barplot

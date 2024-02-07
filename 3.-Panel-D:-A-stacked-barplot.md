## Starting with a simple barplot.

Let's start with a simple plot type and make some tweaks to it. Hide and lock all other panels so we can focus just on panel D.

Drag and drop /Illustrator_PanelD/hbca_barplot_qc_celltype_perc.pdf into our Figure 1. Embed the figure and lets reposition and resize it to roughly fit the panel size we set. Because our x axis is categorical (each bar is a sample) and our y axis is linear, we can linearly resize it without changing the underlying data.

<img src="https://github.com/mulqueenr/2024_DataViz_GCCWorkshop/blob/main/gifs/paneld_embedding.gif">

Let's exclude the cell type key from our framing for now. There are a few problems we have to address. Some of the text is overlapping, squashed, and text must be at least 5pt as per the guidelines. Next we will deal with these. Using *direct selection (A)* we can first remove the clipping mask around the imported PDF figure.

## Changing the text sizing.

Make that text bigger, rename the y axis, and unsquash it!

<img src="https://github.com/mulqueenr/2024_DataViz_GCCWorkshop/blob/main/gifs/paneld_textediting_xaxis.gif">

Now let's do the same for the x-axis. Since our text doesn't quite fit, lets add a 45 degree angle to it.

<img src="https://github.com/mulqueenr/2024_DataViz_GCCWorkshop/blob/main/gifs/paneld_textediting_yaxis.gif">

## Making a quick subpanel for molecular type.

Final let's do some final tweaking, and replace the text on the top of the samples detailing the molecular characteristics with a simplified table.

<img src="https://github.com/mulqueenr/2024_DataViz_GCCWorkshop/blob/main/gifs/paneld_boxes.gif">

And lets recolor the boxes such that + is red and - is black. This can be detailed in a key next to the panel, or we can just say so in the figure caption (either way fits with Nature's guidelines).

<img src="https://github.com/mulqueenr/2024_DataViz_GCCWorkshop/blob/main/gifs/paneld_box_coloring.gif">


Final result (for now!)
<img src="https://github.com/mulqueenr/2024_DataViz_GCCWorkshop/blob/main/gifs/paneld_wip.png">

 
We will use the key to later recolor the celltypes to be consistent with the rest of the figure.
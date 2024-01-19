**ADAPT is designed to analyse greyscale image stacks - colour images should be split into their constituent channels prior to analysis.**

Upon selecting _CALM > Adapt > Analyse Movie_ from ImageJ's _Plugins_ menu, a dialog opens for the user to specify a directory where output data and images will be stored:

![ADAPT_DIR_GUI.png](https://github.com/djpbarry/Adapt/blob/master/content/Select_Output_Location.PNG)

Once a valid directory is provided, the user is requested to designate an image stack as the _Cytoplasmic signal_ (the reference for segmentation) and a second stack, if any, as the _Signal to be correlated_:

![ADAPT_SPECIFY_CHANNELS.png](https://github.com/djpbarry/Adapt/blob/master/content/Channel_Selection.PNG)

**The _cyoplasmic signal_ should consist of a bright cell (or cells) against a dark background - phase contrast images, for example, will result in poor segmentation results.** Any file format readable by FIJI/ImageJ/BioFormats is acceptable as input, so long as each channel is monochrome.

Finally, the user is presented with an interface, through which various parameters may be set:

![ADAPT_Interface.png](https://github.com/djpbarry/Adapt/blob/master/content/UI_Simple.PNG)

Clicking _Preview_ will generate a preview segmentation, as illustrated above for a blebbing HeLa cell expressing GFP and MLC2-RFP. When the _Run_ button is clicked, the analysis proceeds and results are output to the specified directory.
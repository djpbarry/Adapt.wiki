## Running ADAPT

**ADAPT is designed to analyse greyscale image stacks - colour images should be split into their constituent channels prior to analysis.**

Prior to running ADAPT, the user may specify the location of cells in the cytoplasmic channel manually by using ImageJ's [multi-point tool](http://rsbweb.nih.gov/ij/docs/guide/146-19.html):

![POINT_ROI.png](https://bitbucket.org/repo/XMER6z/images/4132640850-POINT_ROI.png)

This may be advisable for highly irregularly-shaped cells. Otherwise, ADAPT will attempt to identify the number of cells in the image automatically.

Upon selecting _CALM > Adapt > Analyse Movie_ from ImageJ's _Plugins_ menu, a dialog opens for the user to specify a directory where output data and images will be stored:

![ADAPT_DIR_GUI.png](https://bitbucket.org/repo/XMER6z/images/2551667487-ADAPT_DIR_GUI.png)

Once a valid directory is provided, the user is requested to designate an image stack as the _Cytoplasmic signal_ (the reference for segmentation) and a second stack, if any, as the _Signal to be correlated_:

![ADAPT_SPECIFY_CHANNELS.png](https://bitbucket.org/repo/XMER6z/images/1791552512-ADAPT_SPECIFY_CHANNELS.png)

**The _cyoplasmic signal_ should consist of a bright cell (or cells) against a dark background - phase contrast images, for example, will result in poor segmentation results.** Any file format readable by FIJI/ImageJ/BioFormats is acceptable as input, so long as each channel is monochrome.

Finally, the user is presented with an interface, through which various parameters may be set:

![ADAPT_Interface.png](https://bitbucket.org/repo/XMER6z/images/2545707897-ADBC_Interface.png)

Clicking _Preview_ will generate a preview segmentation, as illustrated above for a blebbing HeLa cell expressing GFP and MLC2-RFP. When the _Run_ button is clicked, the analysis proceeds and results are output to the specified directory.
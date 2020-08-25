# IPLabViewer()
Welcome to the IPLabImageViewer wiki! Here you will find all the information on how to use IPLabViewer and on all its functionalities
## Overview
The **IPLabViewer* class is an interactive image visualization tool that allows a user to easily display a grayscale image (or list of images), interact with it (doing color scaling operations, changing the colormap, getting the statistics of a specific area), and show a histogram with the values of the image. 

### Instructions
The requirements for it to run are:
* [`matplotlib.pyplot`](https://matplotlib.org/3.2.2/api/_as_gen/matplotlib.pyplot.html), to display images
* [`ipywidgets`](https://ipywidgets.readthedocs.io/en/latest/), to make the image display interactive
* [`numpy`](https://numpy.org/doc/stable/reference/index.html), for mathematical operations on arrays
* [`openCV`](https://docs.opencv.org/2.4/index.html), for Image Processing tasks

To use it in your Jupyter Notebook, type the following commands:
```python
import sys  
sys.path.insert(0, PATH)
from ip_labs_image_viewer import ImageViewer
```
where PATH is the location of the file. In this repository, the file is located in `source_code/lib/ip_labs_image_viewer.py`.

## Content
* [Constructor](#constructor)
* [Widgets](#widgets)
* [Public Methods](#static_methods)
* [Attributes](#attributes)
* [Use Cases](#use_cases)

## <a name="constructor"></a> Constructor 
```python
ImageViewer(image, title = 'title', widgets = False, hist = False, axis = False, cmap = 'gray', pixel_grid = False, binary = False)
```

The construction of instance variables is very flexible. The only strictly required argument is an image or list of images (with a valid matplotlib image shape, e.i. a numpy array with shapes (M, N), (M, N, 3/4)). In the case of RGB\RGBA images, the image viewer object will only keep the first channel. Then, the most basic way to instantiate and ImageViewer() object is by calling it simply with an image as a first argument .
 
``` python
image_viewer_object = ImageViewer(img)
```

This will display the image -with the title *Image 1* and no axis shown- and a simple button with the legend `Show Widgets`. The use case is for a very quick visualization of an image. From this initial view, widgets can be displayed either by clicking the button or by calling [`set_widgets(widgets = True)`](#set_widgets) on the object. The other arguments are optional. 

**Parameters**
* `image_list` (list of numpy arrays): Only mandatory argument, contains the images.
* `axis` (boolean): Display the axis (with pixels as the units) of the image, 
* `binary` (boolean): Force the plot range to be [0, 1]
* <a name="callbacks_"></a> `callbacks (list of functions)`: The callback for your activation button when you want to include extra widgets (see [new_widgets](#new_widgets_)). This function should have as only parameter an image (numpy array), and return a modified image of the same size. 
* `clip_range` (list or tuple of ints): Indicates the min and max values To which all the images will be clipped.  `
* `cmap` (string): A string with the colormap desired for the images (currently accepted are `'gray', 'viridis', 'inferno', 'ocean', 'nipy_spectral', 'copper'`)
* `colorbar` (boolean): Decides whether to set or not the colorbar from the beginning. The colorbar can later be set through the buttons. 
* `fig_title` (`string`): Title for the figure. The figure holding the histograms will add the string `'Histograms'`. Not to be confused with `title`, which sets the title of every individual image.
* `hist` (boolean): Display the histogram, 
* <a name="new_widgets_"></a>`new_widgets (list of ipywidgets)`: List of user-defined widgets, where the last one is a button the activates a desired function (see [callbacks](#callbacks_)).
* `normalize` (boolean): Scale the values of the image to the range [0,1]. 
* `pixel_grid` (boolean): Plot a grid over each pixel.
* `scale_range` (list or tuple of ints): Indicates the min and max values to which all images should be scaled. 
* `single_image` (boolean): Display only one image at a time. In this case, the buttons [*Next*](#button_next) and [*Prev*](#button_prev) will be visible to browse between images. Note that this parameter has priority over `subplots` (see below).
* `subplots` (list or tuple of ints): If given, the Axes in the Figures (both for images and histograms) will have the given shape. If missing, all will be plotted in one row.
* `title` (list of strings): Titles of each of the images. The titles should be given in the same order as the images.
* `widgets` (boolean): Display the widget menu. If set to false, only a button [*Show Widgets*](#button_showw) will be displayed. 
 
Thus, a more complex way of instantiation would be the following:
```python
image_viewer_object = ImageViewer([image1, image2, image3, ...], title = ['title_image1', 'title_image2', 'title_image3'], widgets = True, hist = True)
```

This will display all the images horizontally in one figure, each with its corresponding title (if titles are missing, the title will be set to the name of the variable of each image). To the right, the widget menu with the statistics of each of the images, and below, the histogram of each image (with the same title as the image), including a line that shows the color scaling used. Examples are found in this repository in the file [`source_code/Tests.ipynb`](https://github.com/poldap/IPLABs2020/blob/master/source_code/Tests.ipynb)

## <a name="widgets"></a> Widgets
The widgets are organized in three main groups, where each group is displayed separately (excluding the simple view with only the `Show Widgets` button).
* Inital Menu
    * `Color Scaling` Button: On click, switches to the Brightness and Contrast vew
    * `Show Histogram` Button: On click, displays the histogram of the image below the plot of the image. If there are several images, it displays a histogram for each figure, arranged accordingly. 
    * `Options` Button: Switch to the *Options* menu
    * `Reset Original View` Button: Sets all parameters of the object to its original state
    * `Extra Widgets` Button: If the user declared any additional widgets, this button will access the corresponding menu
    * `Next` and `Prev` Buttons: Browse through the images (only if `single_image` parameter was declared during instantiation).
* Color Scaling Menu
    * `Range Slider`: Set the limits used for color scaling. The values of the slider are in percentage (0-100)
    * `Reset Original View` Button: Sets all parameters of the object to its original state
    * `Back` Button: Returns to the Initial view. 
* Options Menu
    * `Colormap` Dropdown Menu: choose one of the available colormaps.
    * `Show Axis` Button: Show the axis of the images, with pixels as units.
    * `Show Colorbar` Button: Show a colorbar next to each image.
    * `Back` Button: Returns to the Initial view.  
* Extra Widgets Menu (if Applicable):
    * Additional Widgets: The ones you declared through the parameter [`new_widgets`](#new_widgets_)
    * Activation Button: The button (also declared through the parameter `new_widgets`) that will call your activation function (declared through [callbacks](#new_widgets_))
    * `Back` Button: Returns to the Initial view.

All the views include a text box with the statistics of the images, which is updated when zooming on an image.
## <a name="methods"></a> Public Methods
The main methods of the class are listed next. 

### get_histogram()
```python
bins, hist, axs_hist = image_viewer.get_histogram()
```
__Parameters__: None 

__Returns__: 
* bins (list of numpy array): bin edges of the histogram. 
* hist (list of numpy array): values of the histogram on each bin. 
* axs_hist (list of matplotlib Axes): list of the matplotlib.Axes type bar containers which show the plot. 

The bins and the hist (values of each bin) (obtained through the [`numpy.histogram()`](https://numpy.org/doc/stable/reference/generated/numpy.histogram.html) method)

### get_statistics()
```python
mean, std, min_value, max_value, num_channels, size, xlim, ylim, description = image_viewer.get_statistics()
```
__Parameters__: None

__Returns__: 
* mean (list of floats): Mean of each of the plotted images.
* std (list of floats): Standard Deviation of each image (in order).
* min_value (list of floats): minimum value of each image.
* max_value (list of floats): maximum value of each image.
* max_value (list of floats): maximum value of each image.
* num_values (list of ints): number of channels of each image.
* size (list of tuples): size of each image in pixels.
* xlim (list of lists): limits of the axes at the time of calling the function.
* ylim (list of lists): limits of the axes at the time of calling the function.
* description (string): string that recaps all the information. 

### set_axis()
```python
image_viewer.set_axis(axis= False)
```
__Arguments__: 
* axis (boolean, required): Set or hide the axis of the images. Defaults to False

__Returns__: Nothing

### set_colormap()
```python
image_viewer.set_colormap(colormap = 'gray')
```
__Arguments__: 
* colormap (string, required): one of the valid colormaps

__Returns__: Nothing

### set_widgets()
```python
image_viewer.set_widgets(widgets= False)
```
__Arguments__: 
* widgets (boolean, required): Show or hide the axis of the images. Defaults to False

__Returns__: Nothing

### show_histogram()
```python
image_viewer.show_histogram(hist= False)
```
__Arguments__: 
* hist(boolean, required): show or hide the histograms of the images. Defaults to False

__Returns__: Nothing

## <a name="attributes"></a> Attributes
The most relevant attributes are listed below. 
### General
* `self.bins` - List of the bin values of each image
* `self.current_image` - If parameter `single_image = True`, keeps track of the image currently in display. Else, set to None.
* `self.hist` - List of the histogram values of each image
* `self.image_list` - List conttaining the numpy arrays that represent the images
* `self.max` - List of the maximum values of each image
* `self.min` - List of the minimum values of each image
* `self.number_images`- Number of images
* `self.xlim` - List of lists of lists that stores the limits of the x axis
* `self.ylim` - List of lists of lists that stores the limits of the y axis
* `self.view` - Keeps track of the the menu that is currently displayed
### Matplotlib objects
* `self.axs` - List that holds the AxesSubplots of each image
* `self.axs_hist`  - List with the AxesSubplots of each histogram
* `self.im` - List with the AxesImage object of each image
* `self.fig` - Figure to holda all the plots (images)
* `self.fig_hist` - Figure that holds the histograms
### Widgets
* `self.b_and_c_view_rightb` - Ipywidgets box to hold the color scaling menu
* `self.button_b_and_c`- Button to switch to the color scaling menu
* `self.button_back`- Button to switch from the options or color scaling menu to the main menu.
* `self.button_hist`- Button to show or hide histograms
* <a name="button_next"></a>`self.button_next` - Button to browse between images (only when the parameter single_image was originally set to `True`)
* `self.button_options`- Button to switch to the options menu
* <a name="button_prev"></a>`self.button_prev` - Button to browse between images (only when the parameter single_image was originally set to `True`)
* `self.button_reset`- Button to set all parameters of the object to the default
* `self.button_show_axis`- Button to show or hide the axis of the image
* <a name="button_showw"></a>`self.button_show_widgets`- Button to show widgets (only displayed when instantianing an objects with the parameter `widgets = False`)
* `self.dropdown_cmap` - Dropdown menu to choose the colormap of the images
* `self.final_view_hist` - Ipywidgets box that adds the figure holding the histograms to `self.final_view_no_hist` (see below)
* `self.final_view_no_hist` - Ipywidgets box to hold the images (`self.out_fig`) and the widgets
* `self.init_view_rightb` - Ipywidgets box to hold the main menu
* `self.out_image_options` - Ipywidgets box display histograms (display self.out_hist, see below)
* `self.out_fig` - Output widget that holds `sef.fig`
* `self.out_hist` - Output widget that holds `sef.fig_hist`
* `self.slider_clim` - Slider to define the min and max values for color scaling
* `self.stats_text` - Widget to display all the statistics of the images.

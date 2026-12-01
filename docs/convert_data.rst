==========================================
Conform your data
==========================================

:code:`Spot in yeasts` expects a very precise file as its input:

* The file must be a TIFF (no .czi, .nd, ...)
* Both channels must be packed in this TIFF.
* The first channel must contain the spots and the second the brightfield.
* The number of slices is arbitrary.

If your images don't have this form, we provide you with a Fiji/ImageJ plugin that can achieve the conversion. To use it, just proceed as follow:

Install the script 
------------------------------------------

Download the "siy-convert-format.py" script that you can find in the `utils <https://github.com/MontpellierRessourcesImagerie/spots-in-yeasts/tree/master/utils>`_ folder.


Use the macro 
------------------------------------------

1. Launch Fiji/ImageJ
2. In the search area (lower-right of Fiji's window), start typing :code:`siy-convert-format` until the macro shows up.
3. Launch the macro.
4. Launching the macro should open a new window, divided in three sections: I/O, Data and Order.
5. In the I/O section, select your input folder (the folder containing your original images with the inproper format) and your output folder (an empty folder that will receive the converted images).
6. In the Data section, fill the extension used by your images **with the dot** (ex: .czi, .nd)
7. In the Order section, fill the order in which your channels are when you open an image. If you don't have one of the proposed channels (like the nuclei marking for example), leave the field empty (with a "-").
8. Verify a last time your settings and click on the "Launch conversion!" button.

Video tutorial 
------------------------------------------

.. raw:: html

   <iframe width="560" height="315" src="https://www.youtube.com/embed/LqbifHUVYpw" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>


The calculation code used here comes directly from PLOP. Thanks to David Lewis (and the long string of persons that came before him and created this code!)

The purpose of this page is to help you design your mirror cell. The structure that will support your mirror so as to minimize its deflections under its own weight. Only the worst case scenario is looked at here: when the mirror is horizontal and has the max amount of weight on the support with the minimum material thickness available to support it.

Assuming that you have enter the material properties in the first page, select the number of points that you want to use, press on Calc (this can be slow!) and here you go. You should get a result in a couple of seconds (minutes on slow machines).

Various check boxes will let you control what you see/do not see. Unchecking Forces and Mesh can speed things significantly on large cells.

This page generates 3 main outputs:
-	P-V errors. This gives you the delta between the top and bottom parts of your deformed mirror (only the area that are visible are taken into account. The area hidden by the secondary will be ignored!). P-V and RMS errors are indicated both in nano-meters (green light is 555 nm) and in lambda or fraction of the green wavelength. For “Normal” folks, lam/20 is usually “good nough”… for those of you lucky enough to have l/20 Zambuto, get to at least l/40 or 80. Your mirror deserves it!
-	RMS error. This is a much better measure. Let me explain why. A P-V of 1/2 length wave of light is bad (it means that the top cancels the bottom). However, if 90% of your mirror is at ‘0’, 5% at -¼ and 5% at ¼ (P-V=1/2) then you are only loosing 10% of your mirror surface, which is not “that bad”… RMS measurement takes into account not only the height, but the amount of surface at these heights. So, a bad P-V with a great RMS is better than an average P-V and average RMS as RMS “removes” the small outlier areas of the scope. Anyhow, ¼ wave is what is normally considered an OK mirror. If your cell has less than 1/20 wavelength (lambda or lam here), it means that the deformation to your mirror caused by the cell will be very small compared with the overall mirror quality and that there is no need to make the cell any more complicated.
-	“Parts” (bottom left). Gives you the dimensions of the various parts of the cell (triangles and bars) as well as their Center of Gravity as a radius from optical center.

“Show Displacement” will color code the representation of the mirror and give you an indication of how the mirror will deform, where it will be low or high.

“Show Mesh” shows the meshing used by the finite element method calculation.

“Show parts” show the parts that will constitute the mirror cell as well as their COG.

“Show Supports” show where the mirror will be supported.

“Show secondary” show the shadow of the secondary on the mirror. There is no need to optimize the areas that are under the secondary as they do not contribute to the final image!

![](https://raw.githubusercontent.com/Cyrille-de-Brebisson/CBScope/master/Resources/help/CBScope_help_files/image025.png)
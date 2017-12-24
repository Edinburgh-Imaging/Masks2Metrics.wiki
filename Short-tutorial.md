# Short Tutorial 

Download and unzip the folder entitled _[example](https://github.com/Edinburgh-Imaging/Masks2Metrics/tree/master/example.zip)_ located on the home page. It contains 3 manually segmented outer and inner (GM and WM) masks (of the form _1_sfg_l_gmXX.nii_ and _1_sfg_l_wmXX.nii_) which make up part of a subject's left superior frontal gyrus, or SFG. The masks were drawn on the subject's difference volume, T1-T2, rather than their T1 volume in order to improve the image's contrast (Figure 1). 


![Figure 1](https://github.com/Edinburgh-Imaging/Masks2Metrics/blob/master/Figure-T1_T2_T1-T2_3segs.png)

_**Figure 1.**_ _The T1 (a), T2 (b), and difference volume T1-T2 (c) of a healthy 57-year-old male, and a partial segmentation of the left superior frontal gyrus using 3 sets of paired masks, or segments (d). For more accurate GM-WM masks, the paired masks were drawn on the difference volume rather than on the raw T1 volume._


To process these segments, type the following:

<code>[s1_sfg_gm_th,s1_sfg_l_gm_vol,s1_sfg_wm_sa] = masks2metrics(1,3,'sfg','l',3,1)</code>

and hit <code>Enter</code>.

In this example, <code>masks2metrics</code> is applied to subject 1 (<code>subj=1</code>), whose region of interest,'sfg' (<code>roi='sfg'</code>), is situated in the left hemisphere (<code>hem='l'</code>) and has been drawn using 3 sets of paired masks, or segments (<code>segments=3</code>), of the form _1_sfg_l_gmXX.nii_ and _1_sfg_l_wmXX.nii_. The step size to be used for thickness calculations is 3 (<code>step_size=3</code>), and metrics-related GUI will be displayed (<code>draw=1</code>). 

You are next prompted to enter the direction along which the region of interest, i.e., _'sfg'_, is drawn: '1' for saggital (i.e., along the x-axis), '2' for coronal (i.e., along the y-axis), or '3' for axial (i.e., along the z-axis). In this case, it is the axial direction, or z-axis, so type <code>3</code> and hit <code>Enter</code>.

Figure 2 shows snapshots of the metrics calculated in the same axial slice for each of the 3 paired segments, or masks, with one segment per row. Inner to outer mask thickness measurements for the 3 paired masks in a sample slice can be seen in the first column, outer to inner mask thickness measurements in the second column, and ROI volume calculations in the third column. Refer to the 'Additional Figure Information' section on the Wiki home page for extra figure details.


![Figure 2](https://github.com/Edinburgh-Imaging/Masks2Metrics/blob/master/Figure-M2M_results_for_3_segments.png)

_**Figure 2.**_ _A snapshot of Masks2Metrics’s analysis of an ROI defined by 3 paired masks or segments, in a sample slice. Each row represents calculations for one of the segments- row 1 (a-c): segment 1, row 2 (d-f): segment 2, row 3 (g-i): segment 3. The thickness of the ROI is calculated by averaging all nonzero thicknesses- outer to inner (a, d, g) and inner to outer (b, e, h)- across all slices . The ROI’s volume is calculated by summing the ROI’s areas across all segments and slices (c, f, i). Similarly, the inner mask’s surface area is calculated by summing the areas of the 3 segments’ inner (e.g., WM) masks across all slices. Voxel size is incorporated in all the measurements._



The 3 metrics are calculated for the ROI defined by the 3 segments. The final output is as follows: 

<code>s1_sfg_gm_th = </code>

    1.8955


<code>s1_sfg_l_gm_vol = </code>

    1256


<code>s1_sfg_wm_sa = </code>

    423.8885

Additionally, the gyrus's corresponding mean Fréchet and modified Hausdorff distances are saved at the matrix files _1_sfg_l_mean_frechet_step3.mat_ and _1_sfg_l_mean_modified_hausdorff_step3.mat_, respectively.

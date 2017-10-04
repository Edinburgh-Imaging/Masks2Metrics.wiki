Welcome to the Masks2Metrics wiki!
 
**Masks2Metrics (M2M)** is a quick and robust Matlab-based tool that calculates 3 metrics for a given region-of-interest (ROI)- its thickness, its volume, and the surface area of the inner mask. For the case of a gyrus, the 3 metrics would correspond to grey matter thickness, grey matter volume, and white matter surface area. 

**Requirements:**

1. Matlab R2016a, or higher

**Installation:**

1. Download the latest version of **Masks2Metrics** from GitHub into a folder named _Masks2Metrics_. In addition to the Masks2Metrics code, the folder includes external code that is called by the tool, including Nifti Matlab tools and pre-existing distance code (Frechet and the Modified Hausdorff Distance).
2. Add the _Masks2Metrics_ folder to your list of Matlab paths

**Usage:**

The ROI must be defined by paired Nifti (.nii) masks, and drawn continuously along one direction (x-, y- or z-axis). In the case of the ROI being a gyrus, the paired masks would be the corresponding grey matter (GM) and white matter (WM) curves. Paired ROI nifti (.nii) masks are expected to be of the form _subj_roi_hem_gm/wmsegment#.nii_. An example of a pair corresponding to subject 1's right superior frontal gyrus (SFG) would be _1_sfg_r_gm1.nii_ and _1_sfg_r_wm1.nii_. The ROI metrics calculated in that case correspond to grey matter thickness (_GM<sub>th</sub>_), grey matter volume(_GM<sub>vol</sub>_),and white matter surface area (_WM<sub>sa</sub>_).

After browsing to the directory containing the paired masks, the code is run using a single command line of the form:

<code>function [roi_gm_mean_thickness, roi_gm_vol, roi_wm_sa] = masks2metrics(subj, segments, roi, hem, step_size, draw)</code>

The following variables are required as input: 
 - <code>subj</code>: the subject's number
 - <code>segments</code>: the number of paired masks representing the ROI
 - <code>roi</code>: the name of the region of interest that is outlined
 - <code>hem</code>: the hemisphere to which the ROI belongs
 - <code>step_size</code>: used to identify the second endpoint of the line to which the perpendicular will be drawn when measuring ROI thickness
 - <code>draw</code>: 1 to draw slice by slice calculations, including ROI thickness and volume; 0 to exclude all drawings

The function calculates, saves, and outputs 3 variables (Figure 1):
  - <code>roi_gm_th</code>: thickness of the ROI, in mm, and is the mean distance between the outer and inner masks. It is calculated by averaging voxel-by-voxel nonzero thickness measurements taken in two directions (outer to inner mask (Figure 1a), and inner to outer mask (Figure 1b)), in each slice, and following user-specified step size. When the ROI represents a gyrus, the outer and inner masks correspond to GM and WM, and the mean thickness corresponds to gyral or cortical thickness. This part of the code is based on a tool previously developed by C. Gray (Clinical Research Imaging Centre (CRIC), Edinburgh, Scotland, UK) for the purpose of measuring the distance between a stent and the arterial wall inside which it lies. The basics of the CRIC tool with regards to thickness measurements apply to our work, but we have since adapted and expanded it in order to account for complicated curvatures in gyral folding.
  - <code>roi_gm_vol</code>: volume of the entire ROI, in mm<sup>3</sup>, calculated by summing the area of the ROI, e.g., a gyrus, in each slice (Figure 1c).
  - <code>roi_wm_sa</code>: inner mask's surface area, in mm<sup>2</sup>, calculated by summing the length of the inner mask, e.g., WM, in each slice.


![Figure 1](https://github.com/Edinburgh-Imaging/Masks2Metrics/Figure1-gmth_wmsa_gmvol.png)


link:
[Figure 1](https://github.com/Edinburgh-Imaging/Masks2Metrics/Figure1-gmth_wmsa_gmvol.png)

_**Figure 1.**_ _The three metrics calculated by Masks2Metrics are ROI thickness (a,b, in red), inner mask’s surface area (c, in yellow), and ROI volume (c, in blue)._ 



In the event that multiple segments constitute an ROI, the 3 metrics are calculated as follows:
  - <code>roi_gm_th</code>: averaging voxel-by-voxel nonzero thickness measurements made in each slice, for all segments.
  - <code>roi_gm_vol</code>: summing the area of the ROI defined by the multiple segments in every slice.
  - <code>roi_wm_sa</code>: summing the inner mask length (e.g., WM) of every segment in every slice.


**Example:** 

1. Download and unzip the folder entitled _example_. It contains 3 manually segmented outer and inner (GM and WM) masks which make up part of a subject's left superior frontal gyrus, or SFG, and were drawn on the subject's difference volume, T1-T2, rather than their T1 volume in order to improve the image's contrast (Figure 2). 


![Figure 2](https://github.com/Edinburgh-Imaging/Masks2Metrics/Figure2-T1_T2_T1-T2_3segs.png)

_**Figure 2.**_ _The T1 (a), T2 (b), and difference volume T1-T2 (c) of a healthy 57-year-old male, and a partial segmentation of the left superior frontal gyrus using 3 sets of paired masks, or segments (d). For more accurate GM-WM masks, the paired masks were drawn on the difference volume rather than on the raw T1 volume._


To process these segments, type the following:

<code>[s1_sfg_gm_th,s1_sfg_l_gm_vol,s1_sfg_wm_sa] = masks2metrics(1,3,'sfg','l',3,1)</code>

In this example, <code>masks2metrics</code> is applied to subject 1 (<code>subj=1</code>), whose region of interest,'sfg' (<code>roi='sfg'</code>), is situated in the left hemisphere (<code>hem='l'</code>) and has been drawn using 3 sets of paired masks, or segments (<code>segments=3</code>), of the form _1_sfg_l_gmXX.nii_ and _1_sfg_l_wmXX.nii_. The step size to be used for thickness calculations is 3 (<code>step_size=3</code>), and metrics-related GUI will be displayed (<code>draw=1</code>). Figure 3 shows snapshots of the metrics calculated in the same axial slice for each of the 3 paired segments, or masks, with one segment per row. Inner to outer mask thickness measurements for the 3 paired masks in a sample slice can be seen in the first column, outer to inner mask thickness measurements in the second column, and ROI volume calculations in the third column. 


![Figure 3](https://github.com/Edinburgh-Imaging/Masks2Metrics/Figure3-M2M_results_for_3_segments.png)

_**Figure 3.**_ _A snapshot of Masks2Metrics’s analysis of an ROI defined by 3 paired masks or segments, in a sample slice. Each row represents calculations for one of the segments- row 1 (a-c): segment 1, row 2 (d-f): segment 2, row 3 (g-i): segment 3. The thickness of the ROI is calculated by averaging all nonzero thicknesses- outer to inner (a, d, g) and inner to outer (b, e, h)- across all slices . The ROI’s volume is calculated by summing the ROI’s areas across all segments and slices (c, f, i). Similarly, the inner mask’s surface area is calculated by summing the areas of the 3 segments’ inner (e.g., WM) masks across all slices. Voxel size is incorporated in all the measurements._



The 3 metrics are calculated for the ROI defined by the 3 segments. The final output is as follows: 

<code>s1_sfg_gm_th = </code>

    1.8955


<code>s1_sfg_l_gm_vol = </code>

    1256


<code>s1_sfg_wm_sa = </code>

    423.8885





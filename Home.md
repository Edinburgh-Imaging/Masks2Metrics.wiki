Welcome to the Masks2Metrics wiki!
 
**Masks2Metrics (M2M)** is a quick and robust Matlab-based tool that calculates 3 metrics for a given region-of-interest (ROI)- its thickness, its volume, and the surface area of the inner mask. For the case of a gyrus, the 3 metrics would correspond to grey matter thickness, grey matter volume, and white matter surface area. 

**Requirements:**

1. Matlab R2016a, or higher

**Installation:**

1. Download the latest version of **Masks2Metrics** from GitHub into a folder named _Masks2Metrics_. In addition to the Masks2Metrics code, the folder includes external code that is called by the tool, including Nifti Matlab tools and pre-existing distance code (Frechet and the Modified Hausdorff Distance).
2. Add the _Masks2Metrics_ folder to your list of Matlab paths

**Usage:**

The ROI must be defined by paired Nifti (.nii) masks, and drawn continuously along one direction (x-, y- or z-axis). In the case of the ROI being a gyrus, the paired masks would be the corresponding grey matter (GM) and white matter (WM) curves. Paired ROI nifti (.nii) masks are expected to be of the form _subj_roi_hem_gm/wmsegments.nii_. An example of a pair corresponding to subject 1's right superior frontal gyrus (SFG) would be _1_sfg_r_gm1.nii_ and _1_sfg_r_wm1.nii_. The ROI metrics calculated in that case correspond to grey matter thickness (_GM<sub>th</sub>_), grey matter volume(_GM<sub>vol</sub>_),and white matter surface area (_WM<sub>sa</sub>_).

After browsing to the directory containing the paired masks, the code is run using a single command line of the form:

<code>function [roi_gm_mean_thickness, roi_gm_vol, roi_wm_sa] = masks2metrics(subj, segments, roi, hem, step_size, draw)</code>

The following variables are required as input: 
 - <code>subj</code>: the subject's number
 - <code>segments</code>: the number of paired masks representing the ROI
 - <code>roi</code>: the name of the region of interest that is outlined
 - <code>hem</code>: the hemisphere to which the ROI belongs
 - <code>step_size</code>: used to identify the second endpoint of the line to which the perpendicular will be drawn when measuring ROI thickness
 - <code>draw</code>: 1 to draw slice by slice calculations, including ROI thickness and volume; 0 to exclude all drawings

The function outputs and saves 3 variables:
  - <code>roi_gm_th</code>: thickness of the ROI, in mm, and is the mean distance between the outer and inner masks. It is calculated by averaging voxel-by-voxel thickness thickness measurements taken in two directions (outer to inner mask, and inner to outer mask), in every slices, and following user-specified step size. When the ROI represents a gyrus, the outer and inner masks correspond to GM and WM, and the mean thickness corresponds to gyral or cortical thickness. This part of the code is based on a tool previously developed by C. Gray (Clinical Research Imaging Centre (CRIC), Edinburgh, Scotland, UK) for the purpose of measuring the distance between a stent and the arterial wall inside which it lies. The basics of the CRIC tool with regards to thickness measurements apply to our work, but we have since adapted and expanded it in order to account for complicated curvatures in gyral folding.
  - <code>roi_gm_vol</code>: volume of the entire ROI, in mm<sup>3</sup>, calculated by summing the area of the ROI, e.g., a gyrus, in each slice.
  - <code>roi_wm_sa</code>: inner mask's surface area, in mm<sup>2</sup>, calculated by summing the length of the inner mask, e.g., WM, in each slice.

**Example 1:** 

1. Download and unzip the folder entitled _example1_. It contains manually segmented outer and inner (GM and WM) masks which make up the subject's superior frontal gyrus, or SFG, and were drawn on the difference volume, T1-T2. 

<code>[s1_sfg_gm_th,s1_sfg_l_gm_vol,s1_sfg_wm_sa] = masks2metrics(1,1,'sfg','l',3,1)</code>

In this example, <code>masks2metrics</code> is applied to subject 1, whose region of interest,'sfg', is situated in the left hemisphere and has been drawn using one set of paired masks, or segments, _1_sfg_l_gm1.nii_ and _1_sfg_l_wm1.nii_. The step size to be used for thickness calculations is 3, and metrics-related GUI will be displayed.

**Example 2:**

<code>[s3_sfg_gm_th,s3_sfg_l_gm_vol,s3_sfg_wm_sa] = masks2metrics(6,22,'cg','r',3,0)</code>

Here, <code>masks2metrics</code> is applied to subject 6, whose region of interest,'cg', is situated in the right hemisphere and is drawn using 22 sets of paired masks, or segments, of the form _6_cg_r_gmXX.nii_ and _6_cg_r_wmXX.nii_. The step size to be used for thickness calculations is 3 and metrics-related GUI will not be displayed (<code>draw</code>=0).


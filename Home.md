Welcome to the Masks2Metrics wiki!
 
**Masks2Metrics (M2M)** is a quick and robust Matlab-based tool that calculates 3 metrics for a given region-of-interest (ROI)- its thickness, its volume, and the surface area of the inner mask. For the case of a gyrus, the 3 metrics would correspond to grey matter thickness, grey matter volume, and white matter surface area. 

**Requirements:**

1. Matlab R2016a, or higher

**Installation:**

1. Download the latest version of **Masks2Metrics** from GitHub into a folder named _Masks2Metrics_. In addition to the Masks2Metrics code, the folder includes external code that is called by the tool, including Nifti Matlab tools and pre-existing distance code (Euclidean, Frechet and the Modified Hausdorff Distances).
2. Add the _Masks2Metrics_ folder to your list of Matlab paths

**Usage:**

The ROI must be defined by paired NIfTI (.nii, https://nifti.nimh.nih.gov/nifti-1) masks, each of which is drawn continuously in 2D, along one direction (x-, y- or z-axis), as a a set binary pixels. In the case of the ROI being a gyrus, the paired masks would be the corresponding grey matter (GM) and white matter (WM) curves. Paired ROI .nii masks are expected to be of the form _subj_roi_hem_gm/wmsegment#.nii_. An example of a pair corresponding to subject 1's right superior frontal gyrus (SFG) would be _1_sfg_r_gm1.nii_ and _1_sfg_r_wm1.nii_. The ROI metrics calculated in that case correspond to grey matter thickness (_GM<sub>th</sub>_), grey matter volume(_GM<sub>vol</sub>_),and white matter surface area (_WM<sub>sa</sub>_).

The paired NifTi masks can be drawn using software such as MRIcron (http://people.cas.sc.edu/rorden/mricron/index.html), while following the detailed drawing instructions on their website (http://people.cas.sc.edu/rorden/mricron/stats.html).

After browsing to the directory containing the paired masks, the code is run using a single command line of the form:

<code>[roi_gm_mean_thickness, roi_gm_vol, roi_wm_sa] = masks2metrics(subj, segments, roi, hem, step_size, draw)</code>

The following variables are required as input: 
 - <code>subj</code>: the subject's number
 - <code>segments</code>: the number of paired masks representing the ROI
 - <code>roi</code>: the name of the region of interest that is outlined
 - <code>hem</code>: the hemisphere to which the ROI belongs
 - <code>step_size</code>: used to identify the second endpoint of the line to which the perpendicular will be drawn when measuring ROI thickness
 - <code>draw</code>: 1 to draw slice by slice calculations, including ROI thickness and volume; 0 to exclude all drawings

The function calculates, saves, and outputs 3 variables (Figure 1):
  - <code>roi_gm_th</code>: thickness of the ROI, in mm, and is the mean distance between the outer and inner masks. It is calculated by averaging voxel-by-voxel nonzero thickness measurements taken in two directions (outer to inner mask (Figure 1a), and inner to outer mask (Figure 1b)), in each slice, and following user-specified step size. When the ROI represents a gyrus, the outer and inner masks correspond to GM and WM, and the mean thickness corresponds to gyral or cortical thickness. This part of the code is based on a tool previously developed by C. Gray (Edinburgh Imaging and Edinburgh Clinical Research Facility, The University of Edinburgh, Edinburgh, Scotland, UK) for the purpose of measuring the distance between a stent and the arterial wall inside which it lies. The basics of the CRIC tool with regards to thickness measurements apply to our work, but we have since adapted and expanded it in order to account for complicated curvatures in gyral folding.
  - <code>roi_gm_vol</code>: volume of the entire ROI, in mm<sup>3</sup>, calculated by summing the area of the ROI, e.g., a gyrus, in each slice (Figure 1c).
  - <code>roi_wm_sa</code>: inner mask's surface area, in mm<sup>2</sup>, calculated by summing the length of the inner mask, e.g., WM, in each slice (Figure 1c).


![Figure 1](https://github.com/Edinburgh-Imaging/Masks2Metrics/blob/master/Figure-gmth_wmsa_gmvol.png)


_**Figure 1.**_ _The three metrics calculated by Masks2Metrics are ROI thickness (a,b, in red), inner mask’s surface area (c, in yellow), and ROI volume (c, in blue)._ 



In the event that multiple segments constitute an ROI, the 3 metrics are calculated as follows:
  - <code>roi_gm_th</code>: averaging voxel-by-voxel nonzero thickness measurements made in each slice, for all segments.
  - <code>roi_gm_vol</code>: summing the area of the ROI defined by the multiple segments in every slice.
  - <code>roi_wm_sa</code>: summing the inner mask length (e.g., WM) of every segment in every slice.


Additionally, the corresponding mean Frechet and modified Hausdorff distances between the paired masks are calculated and saved as matrices. 

For an example on how this tool can be used, please refer to our _[short tutorial](https://github.com/Edinburgh-Imaging/Masks2Metrics/wiki/Short-tutorial)_ page. A _[workflow](https://github.com/Edinburgh-Imaging/Masks2Metrics/wiki/Workflow)_ page is also available highlighting communication between all the functions.




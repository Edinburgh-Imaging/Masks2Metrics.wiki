Welcome to the Masks2Metrics wiki!
 
Masks2Metrics (M2M) is a quick and robust Matlab-based tool that calculates 3 metrics for a given region-of-interest (ROI)- its thickness, volume,and surface area of the inner mask. For the case of a gyrus, the 3 metrics would correspond to grey matter thickness, grey matter volume, and white matter surface area. 

**Requirements: **

1. Matlab R2016a, or higher

**Installation:**

2. Download the latest version of Masks2Metrics from GitHub into a folder named _Masks2Mretrics_. In addition to the Masks2Metrics code, the folder includes external code that is called by the tool, including Nifti Matlab tools and pre-existing distance code (Frechet and the Modified Hausdorff Distance).
3. Add the _Masks2Metrics_ folder to your list of Matlab paths

**Usage:**

The ROI must be defined by paired Nifti (.nii) masks, and drawn continuously along one direction (x-, y- or z-axis). In the case of the ROI being a gyrus, the paired masks would be the corresponding grey matter (GM) and white matter (WM) curves. Paired ROI nifti (.nii) masks are expected to be of the form _subj_roi_hem_gm/wmsegments.nii_. An example of a pair corresponding to subject 1's right superior frontal gyrus (SFG) would be _1_sfg_r_gm1.nii_ and _1_sfg_r_wm1.nii_. The ROI metrics calculated in that case correspond to grey matter thickness (_GMth_), grey matter volume(_GMvol_),and white matter surface area (_WMsa_).

The code is run using a single command line of the form:
function [roi_gm_mean_thickness, roi_gm_vol, roi_wm_sa] = masks2metrics(subj, segments, roi, hem, step_size, draw)

The following variables are required as input: 
 - subj: the subject's number
 - segments: the number of paired masks representing the ROI
 - roi: the name of the region of interest that is outlined
 - hem: the hemisphere to which the ROI belongs
 - step_size: used to identify the second endpoint of the line to which the perpendicular will be drawn when measuring ROI thickness
 - draw: 1 to draw slice by slice calculations, including ROI thickness and volume; 0 to exclude all drawings

The three outputs are:
  roi_gm_th: ROI thickness, in mm
  roi_gm_vol: ROI volume, in mm^3
  roi_wm_sa: inner mask's surface area, in mm^2

**Example 1:** 

[s1_sfg_gm_th,s1_sfg_l_gm_vol,s1_sfg_wm_sa] = masks2metrics(1,1,'sfg','l',3,1)

In this example, _masks2metrics_ is applied to subject 1, whose region of interest,'sfg', is situated in the left hemisphere and has been drawn using one set of paired masks, or segments, 1_sfg_l_gm1.nii and 1_sfg_l_wm1.nii. The step size to be used for thickness calculations is 3, and metrics-related GUI will be displayed.

**Example 2: **

[s3_sfg_gm_th,s3_sfg_l_gm_vol,s3_sfg_wm_sa] = masks2metrics(6,22,'cg','r',3,0)

Here, _masks2metrics_ is applied to subject 6, whose region of interest,'cg', is situated in the right hemisphere and is drawn using 22 sets of paired masks, or segments, 6_cg_r_gmXX.nii and 6_cg_r_wmXX.nii. The step size to be used for thickness calculations is 3 and metrics-related GUI will not be displayed (_draw_=0).


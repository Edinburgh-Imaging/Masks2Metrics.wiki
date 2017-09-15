Welcome to the Masks2Metrics wiki!
 
Masks2Metrics (M2M) is a Matlab-based tool that calculates 3 metrics for a given region-of-interest (ROI)- its thickness, volume,and surface area of the inner mask. For the case of a gyrus, the 3 metrics would correspond to grey matter thickness, grey matter volume, and white matter surface area. 

Installation:

1. Download Matlab R2016a. 
2. Download the latest version of Masks2Metrics GitHub files into a folder then add that folder to your Matlab path.

Usage:

The ROI must be defined by paired Nifti (.nii) masks, and drawn continuously along one direction (x-, y- or z-axis). In the case of the ROI being a gyrus, the paired masks would be the corresponding grey matter (GM) and white matter (WM) curves. Paired ROI nifti (.nii) masks are expected to be of the form _subj_roi_hem_gm/wmsegments.nii_. An example of a pair corresponding to subject 1's right superior frontal gyrus (SFG) would be _1_sfg_r_gm1.nii_ and _1_sfg_r_wm1.nii_. The ROI metrics calculated in that case correspond to grey matter thickness (_GMth_), grey matter volume(_GMvol_),and white matter surface area (_WMsa_).

Inputs
  subj: subject number
  segments: number of ROI segments making up the ROI. This number will be the same for both WM and GM segments. This allows for flexibility in the event that an ROI is a combination of masks.
  roi: region of interest, e.g. gyrus' name
  hem: left ('l') or right ('r') hemisphere
  step_size: used to identify the line to which the perpendicular will be drawn when measuring thickness. Recommended step size is 3.
  draw: 0 if not wanting to show figures of thickness measurements for
 every slice, 1 if wanting to show them

Outputs:
  roi_gm_th: grey matter thickness, in mm
  roi_gm_vol: grey matter volume, in mm^3
  roi_wm_sa: white matter surface area, in mm^2

Example: [s1_sfg_gm_th,s1_sfg_l_gm_vol,s1_sfg_wm_sa] = masks2metrics(1,1,'sfg','l',3,1)


## This page details the FreeSurfer commands used in the project

## Niyathi - FreeSurfer Commands Used
Reference for FreeSurfer commands used in the MRI processing workflow that includes recon-all-clinical, ZSSR enhancement, and visualization with Freeview. It is structured by use-case and grouped for clarity.
 
### Environment Setup Commands
`export FREESURFER_HOME=/Applications/freesurfer/8.0.0`

`source $FREESURFER_HOME/SetUpFreeSurfer.sh`

`export SUBJECTS_DIR=$FREESURFER_HOME/subjects`

Reload shell:
`source ~/.zshrc  #` or `~/.bash_profile depending on shell`

Check variables:

`echo $FREESURFER_HOME`

`echo $SUBJECTS_DIR`
 
### Clinical Pipeline Command
recon-all-clinical
recon-all-clinical.sh \
  /path/to/T2w_or_T1w_image.nii.gz \
  subject_id.tp1 \
  <num_threads> \
  /path/to/output/folder

Environment variables to prevent hangs:

`export CUDA_VISIBLE_DEVICES="-1"`

`export TF_ENABLE_ONEDNN_OPTS=0`
 
### ZSSR Processing Commands (within script)
These functions are typically called inside a Python workflow but mentioned here for reference:
* low_field_simulator(...)
* do_zssr_recon_slices(...)
* make_nifti(...)

Output naming convention:
*_zssr_noise_True.nii.gz
 
### Visualization with Freeview
`freeview -v \`
  
  `$SUBJECTS_DIR/sub-0001.tp1/mri/brain.mgz \`
  
  `$SUBJECTS_DIR/sub-0001.tp1/mri/aseg.mgz:colormap=lut:opacity=0.4`

<img width="566" alt="image" src="https://github.com/user-attachments/assets/1d17b9be-3f89-4780-b68a-9d8f30c7b993" />

Optional overlays:
  
  `$SUBJECTS_DIR/sub-0001.tp1/mri/wm.mgz \`
  
  `$SUBJECTS_DIR/sub-0001.tp1/mri/aparc+aseg.mgz:colormap=lut:opacity=0.3`
 
### Terminal & Debug Utilities
Kill frozen task:

`ps aux | grep recon-all-clinical`

`kill -9 <PID>`

Threads available:
`sysctl -n hw.logicalcpu`

Change permissions:
`chmod -R u+w /path/to/Processed`
 
### Post-processing Volume Comparison (synthseg.vol.csv)
Scripts will generate statistics in:

$SUBJECTS_DIR/<subject>/stats/synthseg.vol.csv

Use Python, Excel, or R to compare: - Gray/White Matter - CSF, Amygdala, Hippocampus, etc.

Join with ZSSR vs Regular outputs to produce comparative charts.


## GitHub account 

## VS Code:
1. Install VS Code from [here](https://code.visualstudio.com/download)
2. Make sure you have git installed on VS Code - listed under "Source Code" (Ctrl + Shift + G)
3. Install the apps listed below. 
- [ ] Remote – SSH 
- [ ] Remote – SSH: Editing Configuration Files (installing Remote - SSH should have installed this, but check)
- [ ] Remote Explorer (installing Remote - SSH should have installed this, but check)
- [ ] Python 
- [ ] Pylance
- [ ] Git Graph 
- [ ] Code Spell Checker
- [ ] Pretty_imports
- [ ] GitHub copilot
- [ ] GitHub Actions 
- [ ] Link GitHub Issues
4. Clone the correct branch - high_school_projects in the terminal using the command below
`git clone --branch high_school_projects https://github.com/imr-framework/lf-brain-tracking.git`
5. Create a virtual environment for the project - Cmd + Shift + P, select "Python: Create Environment ..."
6. Select the appropriate requirements. txt
7. If you have issues with TensorFlow, then uninstall protobuf and tensorflow \
<code> pip uninstall protobuf <code>
<code> pip uninstall tensorflow <code>

8. Install tensorflow and cuda together \
<code> pip install tensorflow[and-cuda]==2.13.0 <code>

9. Add/Clone the LFSim repo.

10. Download QTAB data and LFSim noise data and add it in appropriate places as per the main script <code> test_zssr.py<code>

## Niyathi - Set-Up
### 1. Install FreeSurfer (macOS)
Download & Setup
1.	Download FreeSurfer from https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall
2.	Extract to /Applications/freesurfer/8.0.0/
3.	Open Terminal and add the following to your ~/.zshrc or ~/.bash_profile:
export FREESURFER_HOME=/Applications/freesurfer/8.0.0
source $FREESURFER_HOME/SetUpFreeSurfer.sh
export SUBJECTS_DIR=$FREESURFER_HOME/subjects
4.	Reload the terminal:
source ~/.zshrc  # or source ~/.bash_profile

Fix Environment Errors
* If you see FREESURFER_HOME must be defined or freeview: command not found, your terminal session hasn’t sourced FreeSurfer properly.
* Validate with: echo $FREESURFER_HOME
 
### 2. Download QTAB Data
To obtain and prepare QTAB data for processing:
1.	Visit the QTAB dataset repository or request access through your lab administrator or the QTAB project lead.
2.	Once data is downloaded, organize it following BIDS structure:

Data/
  
  sub-0001/
    
    ses-01/anat/
      
      sub-0001_ses-01_T2w.nii.gz
    
    ses-02/anat/
      
      sub-0001_ses-02_T2w.nii.gz

3.	Place this structure inside your working directory, e.g.,:
/Users/yourname/Documents/JHU/Data/

Ensure .nii.gz files are valid and accessible before processing.
 
### 3. Using recon-all-clinical (SynthSeg + SynthSR Enhanced Pipeline)
The recon-all-clinical.sh script is a wrapper around FreeSurfer’s pipeline that integrates SynthSeg and SynthSR to enhance anatomical segmentation and image resolution using deep learning models.

Prerequisites:
* A T1w or high-quality T2w image (optionally ZSSR-enhanced)
* recon-all-clinical.sh script located and executable

Example Directory Structure:

Documents/JHU/Processed/
  
  sub-0001/ses-01/anat/
    
    sub-0001_ses-01_T2w.nii.gz

Run recon-all-clinical:

recon-all-clinical.sh \
  
  /Users/niyathigirish/Documents/JHU/Processed/sub-0001/ses-01/anat/sub-0001_ses-01_T2w.nii.gz \
  
  sub-0001.tp1 \
  1 \
  
  /Users/niyathigirish/Documents/JHU/Processed/sub-0001/ses-01
* Arg1: path to input image
* Arg2: FreeSurfer subject ID
* Arg3: Number of threads (use based on your CPU)
* Arg4: Output directory

**WILL COMMIT THE CODE TO BATCH RUN RECON-ALL-CLINICAL AND UPDATE THIS SECTION**
 
### Troubleshooting recon-all-clinical
Freezing after SynthSeg/SynthSR?
* TensorFlow on macOS M1/M2/M4 uses Metal, which can cause silent hangs.

Fix: Force CPU execution

Add to your terminal session before running:
* export CUDA_VISIBLE_DEVICES="-1"
* export TF_ENABLE_ONEDNN_OPTS=0

This disables GPU usage and avoids TensorFlow/Metal hangs.

Disk Permissions

If you get errors like:
* mkdir: Permission denied
* ERROR: cannot find sub-0001.tp1

Use:

chmod -R u+w /path/to/Processed

Or run with elevated rights if absolutely necessary:

sudo recon-all-clinical.sh ...
 
### 4. QTAB ZSSR Enhancement Pipeline
Script Behavior:
1.      Load QTAB .nii.gz images
2.	Downsample using low-field simulation
3.	Apply ZSSR model slice-wise
4.	Output new file: *_zssr_noise_True.nii.gz

Output Example:

sub-0001/ses-01/anat/sub-0001_ses-01_T2w_zssr_noise_True.nii.gz
 
### 5. Viewing FreeSurfer Results in Freeview
Freeview Command:

freeview -v \
  * $SUBJECTS_DIR/sub-0001.tp1/mri/brain.mgz \
  * $SUBJECTS_DIR/sub-0001.tp1/mri/aseg.mgz:colormap=lut:opacity=0.4

Use this to visualize segmented brain regions overlaid on the anatomical scan.
 
### 6. Common Issues and Fixes

Error Message + Fix
* freeview not found + Run source $FREESURFER_HOME/SetUpFreeSurfer.sh
* FOV > 256 + Not fatal — ignore unless recon fails
* MRInormFindControlPoints failed + Use better quality input or SynthSR pre-processed input
* recon-all-clinical not found + Add script directory to your PATH
* Hanging during TensorFlow step + Disable GPU as shown above
 
### 7. Comparing synthseg.vol.csv
* Use Python or a spreadsheet to compare output volumes from FreeSurfer’s synthseg.vol.csv **WILL CREATE A CODE AND UPDATE THIS SECTION**
* Compare the following volumes: ICV, Gray Matter, White Matter Cerebrospinal Fluid, Amygdala, Hippocampus, Caudate, Accumbens, Putamen, Pallidum, & Thalamus
* Combine left and right data when necessary
* Ensure structure names align between files
* Compare between Session 1 and Session 2, as well as between T2W and ZSSR
* Perform statistical analysis
Example comparison columns: | Structure | Volume (Regular) | Volume (ZSSR) | Difference |

If you find no overlapping structures, recon may have failed or skipped segmentations.
 
### 8. Terminal Tips
Stop a frozen task:
* In same terminal: Ctrl + C
* In new window: ps aux | grep recon-all-clinical → kill -9 <PID>
Check threads available:
* sysctl -n hw.logicalcpu
Use threads efficiently:
* export OMP_NUM_THREADS=6  # Or based on your system
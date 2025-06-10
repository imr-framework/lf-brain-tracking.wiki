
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

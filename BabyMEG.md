# Release Plan

# Bug Report

1. You have to start LabView first otherwise MNE-X crashes when stop (MNE-X) is pressed. Limin 9/10/2014 [Status: Solved by Limin 10/20/2014. Add the protection at labview side.]
2. Before starting to record fiff file, send "info" command to achieve the latest gain. Chris 9/17/2014 [Status: Solved by Limin 10/10/2014. Add a new command "infg" to replace "info" command at labview side and MNE-X side.]
3. Pressing the update button of the latest gain can cause the system crash. Therefore, I comment it temporarily. Limin 9/29/2014 [ Status: Solved by Limin 10/08/2014. Solution: Add a new command (infg) to achieve the gain information and set the gain info to fiff header directly.]   
4. The function for setting project and subject do not work at the moment. Limin 9/30/2014
5. The Noise Estimate module's FFT gives strange results. The FFT does not show peak at 60 Hz whereas LabVIEW shows peak for the same channels. Chiran 09/30/2014 [Solved by Limin by using hanning window; 10/16/2014]
6. There is huge delay between acquisition and plotting of data. So for e.g. if we open the door, the change of signals occurs ~14 seconds later. Also consider the fact that we are not using any additional modules. Chiran 09/30/2014 [Status: Solved by Christoph 10/19/2014. The delay is shorted to ~2secs.]
7. Toolbox item of "Update Fiff Info" causes the duplicated display screen.  Limin 10/01/2014  [Solved when 3.is solved. ]
8. The system is not stable enough. To do start/stop frequently can cause the system down.  Limin 10/16/2014


# New requirements

1. We need to add the new functions for online display: i) displaying all channels in one screen. All channels might be overlapped; ii) deselect bad channels. Limin 9/29/2014  
2. Filter the data online (for display purposes only). Filters include High Pass, Low Pass and Notch Filters (60Hz and harmonics). Chiran 9/29/2014
3. Different scales for plotting the FFT in the noise estimate module. Currently, it plots only in logarithmic scale. Chiran 09/30/2014 [Solved by Limin. Add another normal scale display mode. 10/20/2014]
4. Display time elapsed since the recording started. Currently it displays time since MNE-X started. Chiran 10/07/2014

## Scaling issue
- Issue: MNE_BROWSE_RAW you have to put scale to micro tesla -> you can see things (Reference channel?)
- Range: multiply with range you get voltage what is given to the data acquisition system
- Calibration: converts this volt to real world units
- writing raw adjust to raw files

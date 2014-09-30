# Release Plan

# Bug Report

1. You have to start LabView first otherwise MNE-X crashes when stop (MNE-X) is pressed. Limin 9/10/2014
2. Before starting to record fiff file, send "info" command to achieve the latest gain. Chris 9/17/2014
3. Pressing the update button of the latest gain can cause the system crash. Therefore, I comment it temporarily. Limin 9/29/2014
4. Project and subject do not work at the moment. Limin 9/30/2014

# New requirements

1. We need to add the new functions for online display: i) displaying all channels in one screen. All channels might be overlapped; ii) deselect bad channels. Limin 9/29/2014  
2. Filter the data online (for display purposes only). Filters include High Pass, Low Pass and Notch Filters (60Hz and harmonics). Chiran 9/29/2014
3. Different scales for plotting the FFT in the noise estimate module. Currently, it only plots only in logarithmic scale. Chiran 09/30/2014




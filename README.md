# TomatoHyperspectral
This repository includes the meta-data for the following paper:

### Hyperspectral imaging analysis for early detection of tomato bacterial leaf spot disease
**Xuemei Zhang, Boris A. Vinatzer & Song Li**
*Scientific Reports* **14**, 27666 (2024)

We used the software Spectronon to extract ROIs and export pixel intensity data, which served as input for our data analysis workflow. At the presymptomatic stage, we did not observe any visible symptoms, so we randomly selected ROIs and pixels from different leaf areas/structures (see Figure 3 in the publication for details). After symptoms onset, we relied on plant pathology expertise to locate diseased areas and manually select the ROIs and pixels using Spectronon. The ROI and pixel selection was not automated.

As for the image data files,  they were named using the time points with replicate ID, because the uninoculated and inoculated leaves were scanned together to reduce batch effects. The HSI images are not labelled with disease or inoculation status and we kept the inoculation treatment labels in a different “dictionary” file compiled with RGB images of the leaves we scanned using HSI, which served as our ground truth labels. However, these files were lost as our University transition from Google cloud service to MS cloud service. 

There is an alternative way of finding ground truth labels from the raw HSI image data files. If you open the raw image files using Spectronon or an open-source software, it will be easy for you to extract the RGB images and differentiate the symptomatic/inoculated and asymptomatic/uninoculated leaves for 3dai-7dai data. The layout of the leaves would be similar to presymptomatic image files (before 3dai), usually starting from 5 (experiment #2) or 4 (experiment #1) uninoculated leaves and then 5 (experiment #2) or 4 (experiment #1) inoculated leaves. 

If you need more detailed information, please contact the original first author, Dr. Missi Zhang by email. 

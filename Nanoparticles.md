## Example of nanoparticles results

### Set of segmented images
Algorithm usually analyzes set of images from one sample. There is an example using three images.

![40nmAuNP_001](https://github.com/pulcovamon/Nanoparticles_app/assets/115579465/9f090c1f-c234-4d55-b305-62bf0eb056d1)
![40nmAuNP_002](https://github.com/pulcovamon/Nanoparticles_app/assets/115579465/c52619e7-b60e-4685-a910-144c4c3d5b8d)
![40nmAuNP_003](https://github.com/pulcovamon/Nanoparticles_app/assets/115579465/405cd4b5-735b-4403-b752-37b93aff2a93)

### Boxplot
Program uses boxplot and histogram of sizes for visualization of results.

Boxplot compares results from particular images:

![40nmAuNP_boxplot](https://github.com/pulcovamon/Nanoparticles_app/assets/115579465/c6541d83-99d6-4f73-bff9-2bb7ad91a689)

### Histogram
Histogram shows size distribution across all the images from one set.

![40nmAuNP_hist](https://github.com/pulcovamon/Nanoparticles_app/assets/115579465/1822d138-cfda-4948-ad02-c11d419c2caf)

Algorithm also calculates mean value using median and interquartile range. These two values were chosen due to the robustness even if there are outliers. Program can detect these outliers and also detect, if there is larger amount of small structures, which can be seeds (from nanoparticles preparation.




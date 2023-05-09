## Nanorod images are more difficult for analyzing

Nanorods samples were wet, so the background of images is inhomogenous.

### Raw image
![filtered_nr2](https://user-images.githubusercontent.com/115579465/235315675-c054b707-5aee-423c-a2df-ac5bc52d270d.png)

### Binary image
Some nanorods also contain bright parts, so there is problem with segmentation, because algorithm divides it into more particles.

![binarynr2](https://user-images.githubusercontent.com/115579465/235315738-dd5f9e95-61e9-489d-8878-e6f902f067f1.png)

These particles can be eliminated, so the algorithm does not take them in account.

### Segmented and labeled image
There is also problem with watershed, which oversegments particles or is not able to divide them well. This problem was solved with repeated erosion (ultimate erosion), which gives illegible seeds for watershed. There us also problem with bright parts in some nanorods. These nanorods were also oversegmented, so program detects them and removes them from evaluation.

![AuNR_A800nm_002](https://github.com/pulcovamon/Nanoparticles_app/assets/115579465/056c6223-ff73-44ac-8cfb-883ded6e3603)





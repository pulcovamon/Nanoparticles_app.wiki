## Nanorod images are more difficult for analyzing

Nanorods samples were wet, so the background of images is inhomogenous.

![filtered_nr2](https://user-images.githubusercontent.com/115579465/235315675-c054b707-5aee-423c-a2df-ac5bc52d270d.png)

Some nanorods also contain bright parts, so there is problem with segmentation, because algorithm divides it into more particles.

![binarynr2](https://user-images.githubusercontent.com/115579465/235315738-dd5f9e95-61e9-489d-8878-e6f902f067f1.png)

These particles can be eliminated, so the algorithm does not take them in account.

There is also problem with watershed, which oversegments particles or is not able to divide them well, so I don't use distance map as I do with nanoparticles. Instead I use morphological erosion to separate particles and these are used as seeds for watershed. This part still doesn't perform well, optimizing is in process.

![AuNR_A800nm_002](https://user-images.githubusercontent.com/115579465/236341285-5990f068-4359-4184-8b07-afce1ce9e1bb.jpg)

Some nanorods images are simpler for segmentation. Segmentation performs very well on this image:

![AuNR_A800nm_001](https://user-images.githubusercontent.com/115579465/236343265-26d20079-df04-4e5c-b349-55c207b7ace6.jpg)




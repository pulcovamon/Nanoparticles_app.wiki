## Problem with nanorods

Nanorods samples were wet, so the background of images is inhomogenous.

![filtered_nr2](https://user-images.githubusercontent.com/115579465/235315675-c054b707-5aee-423c-a2df-ac5bc52d270d.png)

Some nanorods also contain bright parts, so there is problem with segmentation, because algorithm divides it into more particles.

![binarynr2](https://user-images.githubusercontent.com/115579465/235315738-dd5f9e95-61e9-489d-8878-e6f902f067f1.png)

These particles can be eliminated, so the algorithm does not take them in account.

There is also problem with watershed, which oversegments particles or is not able to divide them well.

![AuNR_A800nm_002](https://user-images.githubusercontent.com/115579465/235315848-6d36743c-6af6-4a3a-a0a9-67e9598c7f14.jpg)

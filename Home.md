## Example how algorithm works

I use nice image as an example, because I am currently trying to optimize the algorithm for worse images.

![algoritmus](https://user-images.githubusercontent.com/115579465/235314531-76904a24-dc99-48b3-abae-659e67e1ae5d.png)

## Input:
Inputs are TEM images of gold nanoparticles and nanorods and .json file, which describes them.
![AuNP_20nm_001](https://user-images.githubusercontent.com/115579465/235315136-f2173148-38ec-440f-ae9f-2d41e605c332.jpg)

## Filtering:
I am using median filtering with kernel size dependent on image scale.

![filtered_100](https://user-images.githubusercontent.com/115579465/235314966-c12860e7-55c3-4bbd-94eb-afb737467a0a.png)

## Binarizing:
I am using otsu thresholding method and combination of erosion and dilation for removing small holes and small objects (clearing image).
I also use Canny edge detection and subtraction of these edges from binary image for better NPs separation.

![binarized](https://user-images.githubusercontent.com/115579465/235315021-66053239-e9e1-4e93-a9af-a6e315ff07ae.png)


## Watershed and Hough transform
First the program performs watershed algorithm with seeds from distance map. HT is performed on regions where NPs are overlapping.

![AuNP_20nm_001](https://user-images.githubusercontent.com/115579465/235315153-b3f9af3e-1d03-4586-9ded-afce07e8cee8.jpg)

## Histogram of sizes:

![AuNP_20nm_001hist](https://user-images.githubusercontent.com/115579465/236340486-b77f9646-55d3-4378-be5c-fee310b44add.jpg)



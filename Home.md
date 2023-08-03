# Welcome to the UAV Automated Rectification Toolbox wiki!

This is based on the [CIRN Qualitative Coastal Imaging Toolbox](https://github.com/Coastal-Imaging-Research-Network/CIRN-Quantitative-Coastal-Imaging-Toolbox). 

### Prerequisites:
* [ffmpeg](https://www.ffmpeg.org/)
* [exiftool](https://exiftool.org/)

### Data input requirements: 
* cameraParam - calibrated camera intrinsics in .mat file (Matlab Toolbox is recommended)
if camera has 2 sets of intrinsics, please call them 'cameraParams_distored' & 'cameraParams_undistored'.
* frame rate to be processed
* local or world grid coordinates - including lat/long of origin, cross-shore and alongshore distance of domain, angle and dxdy

### Still to be added
* reprocess grid if we don't like it
* include DEM into grid
* save images and send to email



[user_input_data.m](https://github.com/AthinaLange/UAV_automated_rectification/blob/main/CODES/user_input_data.m)

- confirm that you get test email
- for every hover day folder repeat process:
    - specify drone system, e.g. DJI or other. Will help define name and duration of videos to be used.
    - find MATLAB camera calibration file for UAV (cameraParameters) - otherwise go do that and come back - should have a distortion and undistorted version of camera calibration (cameraParams_distorted and cameraParams_undistorted) - if only a single calibration (cameraParams)
    - define your data products to be created (do you want to load in a Products .mat file or define them here?)
        - load in .mat file of origin data grid = (Lat, Lon, shorenormal angle) OR define in pop-up window - lat has to be +-90deg, lon +-180 and shorenormal angle within 360deg defined CC from North (see CDIP MOP angle definitions for examples)
        - for every data product that you want to define - select from Grid (cBathy), xTransect (Timestack) or yTransect (there is the option to self define but that still needs to be expanded on)

    - find the minimum number of frames needed to be extracted (2Hz data can be pulled from 10Hz images, but 3Hz cannot. Code will then extract frames at 3Hz and 10Hz)
    
    - Save cameraParameters, extraction frame rate, Products data, number of flights on given day, grid origin, and drone type
 
    - for every flight repeat process:
        - extract meta data from images and videos (REQUIRES EXIFTOOL) - to account for false-start videos, only starting at first full length video (DJI: 5:28min) and going to end - INPUT FOR OTHER SYSTEMS/USES REQUIRED
        - making initial extrinsics guess based on meta data [GPSLatitude, GPSLongitude, RelativeAltitude - zgeoid_offset, CameraYaw + 360, CameraPitch+90, CameraRoll]
        - Extract 1st frame of video to do initial extrinsics calibration on
        - Confirm whether correct cameraParameters are used - assuming a distorted and undistorted camera calibration has been done, confirm which distortion model to use - Default for our flights is distortion correction ON, so cameraParams_undistorted would be used. 
        - use ground control points to obtain initial camera position and pose (extrinsics) - select method to use
          (see Wiki for more info on various options).
            - Option 1: Automated with LiDAR survey
            - Option 2: Manual gcp selection from LiDAR survey
            - Option 3: Manual gcp selection from SfM survey
            - Option 4: Manual gcp selection from GoogleEarth
            - Option 5: Manual gcp selection from targets (QCIT Toolbox)
        - check that grid dimensions for cBathy data and timestacks is appropriate. If not, follow prompt until you are happy (currently requires input, changed grid cannot be a file).
        - send email with provided information:
            - Origin coordinates
            - initial extrinsics guess
            - gcp-corrected extrinsics with method note
            - frame rate of data to be extracted
            - Products to produce with type, frame rate and dimensions
            - Distortion-corrected image, GCP image,  Rectified grid, and timestacks on oblique image

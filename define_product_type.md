[define_product_type.m](https://github.com/AthinaLange/UAV_automated_rectification/blob/main/CODES/define_product_type.m)

Input for every data type:
  - for Grid:
    - frame rate (assuming max frame rate of the camera is 30Hz) 
               - Offshore cross-shore extent in meters from Origin - grid extended to 700m offshore? -> 700
               - Onshore cross-shore extent in meters from Origin - grid starts at 100m back/onshore from origin -> 100
               - southern alongshore extent in meters from Origin - grid extends 300m south of origin -> 300 (if shorenormal angle < 180deg, assuming East Coast and southern limit is to the right of origin when looking offshore, if shorenormal angle > 180deg, assuming West Coast and southern limit is to the left of origin, looking offshore)
               - northern alongshore extent in meters from Origin - grid extends 300m north of origin -> 300 (if shorenormal angle < 180deg, assuming East Coast and northern limit is to the left of origin when looking offshore, if shorenormal angle > 180deg, assuming West Coast and northern limit is to the right of origin, looking offshore)
               - dx and dy in meters - cross-shore and alongshore grid spacing
               - z in appropriate datum - STILL NEED TO ADD IN DEM OPTION
              
            - for xTransect:
               - frame rate (assuming max frame rate of the camera is 30Hz)
               - Offshore cross-shore extent in meters from Origin - timestack extended to 700m offshore? -> 700
               - Onshore cross-shore extent in meters from Origin - timestack starts at 100m back/onshore from origin -> 100
               - alongshore locations of transects in meters from Origin - can be either comma-separated list (-100, 0, 100) or array ([-100: 100:100])
               - dx in meters - cross-shore spacing
               - z in appropriate datum - STILL NEED TO ADD IN DEM OPTION
            - for yTransect:
               - frame rate (assuming max frame rate of the camera is 30Hz)
               - southern alongshore extent in meters from Origin - transect extends 300m south of origin -> 300 (if shorenormal angle < 180deg, assuming East Coast and southern limit is to the right of origin when looking offshore, if shorenormal angle > 180deg, assuming West Coast and southern limit is to the left of origin, looking offshore)
               - northern alongshore extent in meters from Origin - transect extends 300m north of origin -> 300 (if shorenormal angle < 180deg, assuming East Coast and northern limit is to the left of origin when looking offshore, if shorenormal angle > 180deg, assuming West Coast and northern limit is to the right of origin, looking offshore)
               - cross-shore locations of transects in meters from Origin - can be either comma-separated list (100, 200, 300) or array ([100: 100:300]) - assuming only looking offshore of origin
               - dy in meters - alongshore spacing
               - z in appropriate datum - STILL NEED TO ADD IN DEM OPTION
          
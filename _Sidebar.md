# UAV automated rectification toolbox
- [Overview]
- [Purpose]
- [Workflow]
- [Script Descriptions]
   - [input_day_flight_data]
   - [extract_images_from_UAV]
   - [run_extrinsics]
   - [get_products]
- [Sub-Function Descriptions]
   - [select_timezone]
   - [user_input_products]
   - [get_metadata]
   - [find_file_format_id]
   - [select_survey_gcp]
   - [select_image_gcp]
   - [select_target_gcp]
   - [define_ocean_mask]
   - [apply_binary_mask]
   - [plot_grid]
   - [define_grid]
   - [plot_xtransect]
   - [define_xtransect]
   - [plot_ytransect]
   - [define_ytransect]
   - [extract_images]
   - [combine_images]
   - [get_extrinsics_fd]
   - [plot_panorama]
   - [getCoords]
   - [select_data_from_text_file]
   - [load_pointcloud]
   - [select_pointcloud_scp]
   - [select_pcshow_point]
- [Equations & Coordinate System Definitions]
- [References]



[Overview]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/Overview
[Purpose]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/Purpose
[Workflow]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/Workflow
[Script Descriptions]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/Script-Descriptions
[input_day_flight_data]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/input_day_flight_data
[extract_images_from_UAV]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/extract_images_from_UAV
[run_extrinsics]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/run_extrinsics
[get_products]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/get_products
[Sub-Function Descriptions]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/Sub%E2%80%90Function-Descriptions
[select_timezone]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/select_timezone
[user_input_products]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/user_input_products
[get_metadata]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/get_metadata
[find_file_format_id]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/fine_file_format_id
[select_survey_gcp]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/select_survey_gcp
[select_image_gcp]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/select_image_gcp
[select_target_gcp]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/select_target_gcp
[define_ocean_mask]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/define_ocean_mask
[apply_binary_mask]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/apply_binary_mask
[plot_grid]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/plot_grid
[define_grid]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/define_grid
[plot_xtransect]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/plot_xtransect
[define_xtransect]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/define_xtransect
[plot_ytransect]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/plot_ytransect
[define_ytransect]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/define_ytransect
[extract_images]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/extract_images
[combine_images]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/combine_images
[get_extrinsics_fd]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/get_extrinsics_fd
[plot_panorama]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/plot_panorama
[getCoords]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/getCoords
[select_data_from_text_file]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/select_data_from_text_file
[load_pointcloud]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/load_pointcloud
[select_pointcloud_scp]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/select_pointcloud_scp
[select_pcshow_point]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/select_pcshow_point
[Equations & Coordinate System Definitions]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/Equations-&-Coordinate-System-Definitions
[References]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/References
# UAV automated rectification toolbox
- [Overview]
- [Input Requirements]
- [Script Descriptions]
   - [input_day_flight_data]
   - [extract_images_from_UAV]
   - [run_extrinsics]
   - [get_products]
   - [save_products]
- [Sub-Function Descriptions]
   - [apply_binary_mask]
   - [combine_images]
   - [define_grid]
   - [define_xtransect]
   - [define_ytransect]
   - [detectFeatures]
   - [extract_images]
   - [find_file_format_id]
   - [get_extrinsics_fd]
   - [get_metadata]
   - [getCoords]
   - [load_pointcloud]
   - [plot_grid]
   - [plot_panorama]
   - [plot_rectified_image_rotation]
   - [plot_xtransects]
   - [plot_ytransects]
   - [save_rectified_image]
   - [select_data_from_text_file]
   - [select_image_gcp]
   - [select_ocean_mask]
   - [select_pcshow_point]
   - [select_pointcloud_gcp]
   - [select_survey_gcp]
   - [select_target_gcp]
   - [select_timezone]
   - [user_input_products]
- [Equations & Coordinate System Definitions]
- [Installation Help]
- [References]



[Overview]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/
[Input Requirements]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/Input-Requirements/
[Script Descriptions]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/Script-Descriptions
[input_day_flight_data]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/input_day_flight_data
[extract_images_from_UAV]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/extract_images_from_UAV
[run_extrinsics]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/run_extrinsics
[get_products]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/get_products
[save_products]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/save_products

[Sub-Function Descriptions]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/Sub%E2%80%90Function-Descriptions
[select_timezone]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/select_timezone
[user_input_products]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/user_input_products
[get_metadata]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/get_metadata
[find_file_format_id]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/fine_file_format_id
[select_survey_gcp]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/select_survey_gcp
[select_image_gcp]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/select_image_gcp
[select_target_gcp]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/select_target_gcp
[select_ocean_mask]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/select_ocean_mask
[apply_binary_mask]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/apply_binary_mask
[plot_grid]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/plot_grid
[define_grid]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/define_grid
[plot_xtransects]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/plot_xtransects
[define_xtransect]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/define_xtransect
[plot_ytransects]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/plot_ytransects
[define_ytransect]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/define_ytransect
[extract_images]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/extract_images
[combine_images]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/combine_images
[detectFeatures]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/detectFeatures
[get_extrinsics_fd]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/get_extrinsics_fd
[plot_panorama]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/plot_panorama
[plot_rectified_image_rotation]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/plot_rectified_image_rotation
[getCoords]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/getCoords
[select_data_from_text_file]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/select_data_from_text_file
[load_pointcloud]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/load_pointcloud
[select_pointcloud_gcp]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/select_pointcloud_gcp
[select_pcshow_point]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/select_pcshow_point
[save_rectified_image]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/save_rectified_image
[Equations & Coordinate System Definitions]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/Equations-&-Coordinate-System-Definitions
[Installation Help]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/Installation-Help
[References]: https://github.com/AthinaLange/UAV_automated_rectification/wiki/references
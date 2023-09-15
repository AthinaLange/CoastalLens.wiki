# [extract_images.m] https://github.com/AthinaLange/UAV_automated_rectification/blob/main/CODES/extract_images.m

- for each day and flight:
    - for each extraction frame rate:
        - make directory for given extraction frame rate (e.g. images_10Hz/)
        - for each movie in directory: extract images from video at extraction frame rate using ffmpeg (images placed in new subfolder)
        - move images from movie subfolders into extraction rate directory (e.g. images_10Hz/) and name images sequentially. delete movie subfolders.
    - send email that image extraction complete

This directory stores per-episode pipeline outputs. When you run the notebook or scripts, subfolders are created automatically, for example:

results/<episode_number>/
  temporary_crops/
  temporary_jsons/
  cropped_faces/
  cropped_faces_json/
  presized_tem_cropped_faces/
  presized_tem_padding_info.pkl
  ocr_results/
  style_transferred_images/
  face_swapped_images/
  final_result/

Episode numbers match the folders under dataset/<episode_number>/ (img, label, etc.). Nothing is committed here by default except this note; add the episode folders locally when you run the project.

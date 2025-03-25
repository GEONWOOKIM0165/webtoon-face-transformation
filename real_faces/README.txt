Place reference face images here for the face-swap step (the identity you want on the webtoon protagonist).

Important: scripts/faceswap.py lists only the top level of this directory and treats each entry as an image file. Put your reference photos as files directly under real_faces/ (e.g. chris.jpg, tony.png), not inside nested folders.

Each reference image is paired with every style-transferred webtoon face; outputs go under results/<episode>/face_swapped_images/<stem_of_reference_file>/.

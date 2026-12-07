CMPE 537 - Project 2 - provided image sequences (rendered with Blender, exact ground truth)
=====================================================================================================

Four sequences of 7 images each, 800 x 600 pixels, one folder per sequence. The middle image (index 3) is the
reference of every sequence. The images in a sequence overlap by about 80 % between neighbours.

  rotation/             the camera stays at one spot and turns right in 12 degree steps (-36 ... +36 degrees)
  rotation_exposure/    the same 7 views, but the exposure changes from image to image (like auto-exposure)
  translation_planar/   the camera moves sideways in 0.5 m steps (-1.5 ... +1.5 m); the scene is FLAT: a large
                        mural on a slanted wall that shows the same street as translation_depth/
  translation_depth/    the same camera path, but the real 3D street scene (objects 3 m to 16 m away)

Every folder contains
  000.jpg ... 006.jpg   the images
  depth/000.png ...     depth maps: 16-bit PNG, value = z-depth in millimetres along the optical axis,
                        0 = no surface (sky, or farther than 65 m). Load with cv2.imread(f, cv2.IMREAD_UNCHANGED).
  gt.json               ground truth (see below)
  gt_mosaic.png         (rotation, rotation_exposure, translation_planar) the true mosaic in the frame of the
                        reference image, rendered directly. Pixel (u, v) of this image corresponds to
                        reference-image pixel (u + x0, v + y0) with (x0, y0) = gt["gt_mosaic"]["origin_xy"].

gt.json
  image_size    [800, 600]
  K             3 x 3 intrinsic matrix; no lens distortion. Pixel centres are at integer coordinates
                (OpenCV convention), so the principal point is (399.5, 299.5).
  cameras[i]    R_cw (3 x 3 world-to-camera rotation) and C (camera centre in the world, metres):
                x_cam = R_cw (X_world - C). Camera axes: x right, y down, z forward (OpenCV).
  H_to_ref[i]   (rotation, rotation_exposure, translation_planar only) 3 x 3 homography that maps pixels of image i
                to pixels of the reference image. The homography from image i to image j is
                inverse(H_to_ref[j]) @ H_to_ref[i]. A translating camera in front of a 3D scene has no such
                homography, which is why translation_depth/ has none.
  gt_mosaic     file name, origin_xy and size of the true mosaic (see above).

phase1_pairs/         the seven image pairs shown in Table 2 of the Phase 1 description (480 x 360 pixels,
                      <name>_0.jpg and <name>_1.jpg). No ground truth: use them to test your Phase 1 predictions.

Everything is synthetic, so the ground truth is exact up to rounding. Corresponding pixels between two views can be
computed from depth and pose alone (back-project with the depth of image i, move to camera j, project); this also
works for translation_depth/, and it is how correct and wrong matches are told apart there.

Credits: scenes built and rendered with Blender (blender.org). Photographic textures are the scikit-image sample
images 'astronaut' (NASA, public domain), 'coffee' (Rachel Michetti, CC0), 'chelsea' (Stefan van der Walt, CC0),
'rocket' (SpaceX, public domain), 'hubble_deep_field' (NASA/ESA, public domain), 'gravel' (CC0Textures, CC0).

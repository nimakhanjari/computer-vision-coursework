# Computer Vision Coursework

University computer vision work by **Nima Khanjari and Behrad Binaei Haghighi**. The original notebook credits are retained; this repository does not assign the collaborative implementation to one author.

| Module | Work demonstrated |
|---|---|
| `HW1` | Color spaces, image manipulation, and image/video processing with OpenCV |
| `HW2` | CAPTCHA generation, salt-and-pepper noise, filtering, and binary image cleanup |
| `fashion-mnist` | PyTorch feedforward classification, training, and evaluation on Fashion-MNIST |

## Run

Install `requirements.txt`, launch `jupyter notebook`, and open a notebook. Run each notebook with its containing directory as the working directory. Fashion-MNIST is downloaded by Torchvision and needs internet on its first run. Some explanations are in Persian, as in the original submission.

## Provenance and scope

These are course exercises, not novel research claims. Local input images and CAPTCHA examples are retained. Saved execution outputs were cleared during portfolio preparation; rerun to obtain current results. No new accuracy or performance result is claimed. The separate Pix2Pix repository contains the final course project.

## Portability maintenance

HW1 uses the included relative image path. CAPTCHA generation falls back to Pillow's bundled font when Arial is unavailable; resulting CAPTCHA shapes may differ from the archived samples. Notebook syntax was checked, but full vision training and interactive video cells were not rerun.

# Neural Style Transfer for Images and Video

**PyTorch · Residual image-transform network · VGG16 perceptual loss · Foreground and background video stylization**

Applies the look of a painting to photos and video in a single fast pass. A feed-forward network is trained once per style with a VGG16 perceptual loss, then stylizes new images without slow per-image optimization. The video results apply styles separately to the foreground, the background, or the whole frame.

## Video results

| Background stylization | Foreground stylization | Combined stylization |
| --- | --- | --- |
| ![Background stylization](results/background-gif.gif) | ![Foreground stylization](results/foreground-gif.gif) | ![Combined stylization](results/styled-gif.gif) |

Full clips: [original video](results/Original.mp4), [foreground-styled](results/Foreground-styled.mp4), [background-styled](results/background-style.mp4) and [fully styled](results/Styled.mp4).

## Image results

| Content | Mosaic | Candy | Starry Night |
| --- | --- | --- | --- |
| ![Content image](showcase/content.jpg) | ![Mosaic stylization](showcase/mosaic.jpg) | ![Candy stylization](showcase/candy.jpg) | ![Starry Night stylization](showcase/starry.jpg) |

More content and style combinations are in the [example gallery](data/examples/).

## How it works

```mermaid
flowchart LR
    A[Content image] --> B[Residual transform network] --> C[Stylized image]
    C --> D[VGG16 perceptual features]
    E[Style image] --> D
    D --> F[Content, style and total variation losses]
    F --> B
```

- A residual convolutional image-transform network (`models/definitions/transformer_net.py`).
- VGG16 features for perceptual content loss and Gram-matrix style loss (`models/definitions/perceptual_loss_net.py`).
- Optional total-variation regularization and TensorBoard logging in `training_script.py`.
- Single-image and folder stylization in `stylization_script.py`.

## Running it

`environment.yml` lists the environment used (Python 3.8.3, PyTorch 1.5.0).

1. Place MS COCO training images under `data/mscoco/` and style images under `data/style-images/`.
2. Train a style:

   ```bash
   python training_script.py --style_img_name mosaic.jpg --num_of_epochs 2
   ```

3. Stylize an image with a trained checkpoint in `models/binaries/`:

   ```bash
   python stylization_script.py --content_input taj_mahal.jpg --model_name mosaic_4e5_e2.pth
   ```

Training data and checkpoints are not stored in the repository. The included Python scripts cover image training and stylization. A [source-only download](source.zip) and [file index](SOURCE_INDEX.md) are included.

## Acknowledgments

Builds on the perceptual-loss approach of Johnson et al. and the artistic style-transfer work of Gatys et al. PyTorch, torchvision, VGG weights and TensorBoard keep their own licences.

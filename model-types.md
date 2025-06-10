For images that have compression artifacts (e.g. low-res images from Google, Pintrest, etc.) use FBCNN, the slider is only available for this mode, and affects how much strength goes into removing compression, use start out with a value between 20-35 for most images, then adjust per needs.

SCUNet is more adapt at removing noise (e.g. ISO noise, grainy looking, or speckled).

However, SCUNet can also remove compression, but it doesn't support a variable amount of smoothing (slider)

the 'grey' FBCNN models are designed for greyscale images, 'double grey' is for the former, but also compressed twice, e.g., saving as jpeg, doing edits, saving as jpeg again.

The 'grey-15/25/50' models (for SCUNet) are also grayscale images with different levels of noise and detail preservation levels.

The 'PSNR' variant of SCUNet tries to pixel-match the original image as closely as possible, so it looks mathematically 'right' but can look too smooth or dull.

'GAN' sacrifices near-perfect accuracy to add realistic textures or details, which can look more natural.

So try both and see which one suits your image better.
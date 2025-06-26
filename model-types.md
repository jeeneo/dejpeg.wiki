## What is this app for?

This app is designed to remove JPEG compression artifacts (FBCNN) and denoise images (SCUNet)

however, this isn't "AI" or image upscaling, your images stay the same resolution. It's meant to provide a cleaner image, which can produce better results if you do use "AI enhancers", but that can make them look uglier or create unpleasant artifacts/blending (my opinion).

This app preserves details (mostly) and doesn't harm or ruin the final image.

## Which models to use?

For images that have compression artifacts (e.g. low-res images from Google, Pinterest, Instagram, or even GIF artifacts, etc.), use FBCNN. However, this app doesn't support processing GIF animations yet. The slider is only available for this mode, and affects how much strength goes into removing compression. Start with a value between 35-50 for most images, then adjust per needs.

SCUNet is more adept at removing noise (e.g. ISO noise, grainy looking, or speckled).

SCUNet can also remove compression and GIF artifacts, but it doesn't support a variable amount of smoothing.

## What are the other models for?

Note: the base models, `FBCNN_color` and `SCUNet`'s `PSNR/GAN`, are color models.

The "grey" FBCNN model is designed for greyscale images. "grey double" is also for greyscale but optimized for images saved and re-saved as JPEG. (e.g, edited/resized twice both saving as JPEG)

The "grey 15/25/50" SCUNet models are only for greyscale images, with different levels of noise removal, the higher the number, the more noise is removed.

The "PSNR" variant of SCUNet tries to pixel-match the original image as closely as possible, so it looks mathematically correct but may appear overly smooth.

"GAN" sacrifices pixel-perfect accuracy to add realistic textures or details, which can look more natural. As with most cases, try both and see which one suits your image better.
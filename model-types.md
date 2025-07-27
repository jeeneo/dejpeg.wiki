## What is this app for?

This app is designed to remove image compression, noise, or other unpleasant image artifacts

Note: this isn't "AI" or image upscaling, your images stay the same resolution.
It's meant to provide a cleaner image, which can produce better results if you do use "AI enhancers", but that can make them look uglier or create unpleasant artifacts/blending (my opinion), see [2x++ models when???](https://github.com/jeeneo/dejpeg/wiki/model-requests#2x-models-when) for more information.

## Which models to use?

### [FBCNN](https://github.com/jiaxi-jiang/FBCNN)

Use for images that have JPEG compression (e.g. low-res images from Google, Pinterest, Instagram, that random forum, etc).

Example below:

<img width="509" height="390" alt="image" src="https://github.com/user-attachments/assets/de7e7da6-c5ab-4578-b43b-68ae9ee09d68" />

(this image contains obvious JPEG compression but eagle-eyed viewers might be able to see the slight PNG compression/banding in the 0% area as well)

The slider is available for FBCNN models only, and affects how much strength goes into removing compression, values around 30/50 for minor compression, and 70+ for heavy removal, afterward it begins to get noticeably smoother.

The base model is `color`, the `grey` FBCNN models are for black and white images, `grey double` is for images saved and re-saved as JPEG. (edited/resized twice both saving as JPEG)

### [SCUNet](https://github.com/cszn/SCUNet)

`SCUNet` is more adept at removing noise (e.g. ISO noise, grainy looking or speckled).

It can also remove compression and GIF artifacts, to some degree.

The "grey 15/25/50" SCUNet models are only for greyscale images as well, with different levels of noise removal.

Higher the number, the more noise is removed.

The "PSNR" variant tries to pixel-match the original image as closely as possible, so it looks mathematically correct but may appear overly smooth.

"GAN" sacrifices pixel-perfect accuracy to add realistic textures or details, which can look more natural. As with most cases, try both and see which one suits your image better.

### Other models?

We (I) support other ONNX models (by essentially guessing the params) to allow you to run your own `1x` models without needing to compile it yourself. Neat huh?

I (we) have my (our) own library of pre-converted models under the [experimental](https://github.com/jeeneo/dejpeg-experimental) page.

There's not much documentation for those simply because the original creator(s) didn't provide more than a basic description of what it was trained for, they will be added later on after the initial testing is completed.
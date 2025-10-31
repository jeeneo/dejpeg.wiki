### requests

Please only request `1x` models, any 2x or more requests will be given reasons for, but still closed.

You can look at [OpenModelDB](https://openmodeldb.info/?t=scale%3A1)'s list for `1x` models, or any other site that hosts models of that type.

Search the existing requested models before submitting

Then, file an [issue](https://github.com/jeeneo/dejpeg/issues/new) with the name of the model, and a link to its page, example:

Title: (model name followed by what its application is)

`Please add FatCatsv8, useful for making cats fatter!`

Description: (a link to the model, followed by some optional remarks, concerns, or what you tried already)

`I converted it using PTH2ONNX_alpha-beta_0.12-hotfix8 but the image of a flower came out looking like chicken noodles in your app!`

----
### 2x++ models when???

For the time being, DeJPEG will only support 1x models, 2x, 4x, etc, ("upscaling" models) will not be officially supported as there are plenty of "super res AI enhancers" available, and so many models exist with many differing results of what is "good", and also requires more processing power and consumption for what it's worth, i'd recommend a desktop anyway since GPUs are better at that than phones.

Q: but jeeneo, why does X app work faster? its also is offline as well!

A: some nonfree apps (eg. [SuperImage Pro](https://superimage.io), which has an Android version) ~~use close source libraries, e.g. Snapdragon devices have Qualcomm's NPU/Hexagon processing APIs, which drastically improves interference (in this case, upscaling) time by a magnitude way better than CPU, however Qualcomm is very strict about how people use their library and would require me to give them tons of personal information (address, credit card number, et. al. which I am not comfortable with for a hobby app). That also means this app couldn't be open source (at least not fully) and could only be compiled by people who also have access to QComs library.~~ i was wrong, oops.

axtualle QNN SDK is freely downloadable, but models need to be specially converted.

FBCNN is not compatible, and im unsure of SCUNet, but most of these models are fixed-size input weights, meaning the image would be forcibly chunked at regardless of the size, so this is not going to be implemented anytime soon
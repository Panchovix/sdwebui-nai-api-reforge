# sdwebui-nai-api - Novel AI Image Gen in stable-diffusion webui

### An an extension for A1111's stable-diffusion-webui that pulls images using NovelAI's Image Generation Tool API.

#### Requires an active Novel AI account with Opus or Anlas to spend (NOT FREE). You will need to generate a NovelAI API Token for your account, and enter it into the NAI API section in sd-webui settings menu. See [https://docs.sillytavern.app/usage/api-connections/novelai] for details on generating an API key.

Install using "Extensions > Install from URL" using the repo's URL.

### reForge fork

This fork targets reForge on Gradio 4. On Gradio 3 it falls back to the original component arguments, and it no longer imports a module that Forge Neo removed. Changes over upstream:

- Reference images (Precise Reference and V3 Vibe) are prepared in Python, so they work on Gradio 4 and through the HTTP API (`/sdapi/v1/*`, images as base64).
- API key: read from the `NAI_API_KEY` environment variable, then from a key file (`NAI_API_KEY_FILE`, default `~/.config/reforge/novelai.key`), then from Settings. A key typed in Settings is kept in memory for the session only: it is never written to `config.json` nor returned by `/sdapi/v1/options`.
- V5: "transparent background" in the prompt asks NovelAI for a real alpha channel, and the stealth info keeps it. Vibe Transfer is hidden on V5 models, NovelAI only offers Precise Reference there.
- NovelAI upscale as a Director Tools mode in img2img (can cost Anlas, needs the Opus free limit disabled).
- Fixes for errors with DDIM, Two Pass, alternate masking and Recolorize, and no Gradio 3 deprecation warnings at startup.

- Supports Text2Image, Image2Image, and Inpainting using NovelAI's API
- Supports an A1111 style img2img inpainting mode with an adjustable Denoise Strength.
- Supports a number of A1111 scripts/extensions, such as XYZ Grid generation, Wildcards, Adetailer, SD Upscale
- Allows much higher precision Inpainting masks, as well as uploading masks from other sources.
- Allows feeding NAI generations directly into A1111's Local Image2Image, for a sort of multi-model hi-res fix.
- Automatically translates A1111 format weighted prompts to NovelAI's format eg (1girl:1.1) > {{1girl}} (Values can't be 1:1, but should be close enough)
- Includes a modified version of the Stealth PNG Info extension to fully support NovelAI's stealth PNG info, for sites that strip metadata.
- Optionally Enforces Opus' Free generation limits to avoid wasting Anlas
- Always download every generated image, with A1111's custom filename support

Most locally run extension are NOT supported, obviously. Anything that alter's model behavior is a no go. 
It does support basic extensions/Scripts that only modify generation parameters such as wildcards, or intiate generation, such as XYZ Grid, ADetailer, and SD Upscale.
Running this with certain extensions on may break things. 
 
### Note that this is compltely unaffiliated with NovelAI, and I can make no guarantees as to whether this is an allowable usage of Novel AI's services. However, since they provide the means for you to generate an API Token, I believe it is an acceptable use. IE use at you own risk, but you are probably ok if you don't do something stupid like leave generate forever on for days.


#### Unsupported/TODO
- NAI ControlNet Tools - Not sure how CN works in NAI, not worth worrying about until NAIv3 supports 'em
- NAI Batch support - This isn't free in the only NAI offering worth paying for, so I haven't bothered. (A1111 Batches are pulled sequentially)
- Separate Prompts for NAI/Local in Two pass Image2Image mode.

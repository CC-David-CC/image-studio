# Image Studio

## Try Image Studio

Sign in to open Image Studio on the WebOS desktop. Choose **From device** to preview a PNG, JPEG or WebP, or select **From Files**. Use **Download PNG** to keep a local copy or save the displayed layer to Files.

To generate, enter a prompt, pick an output size and optionally set a whole-number seed. Review the price and your balance before choosing **Generate image**. Use **Preview layer** to switch between the reference and the generated image. Save the desired layer before closing.

If the server is paused, choose **Recheck service** to refresh the price and availability. Your prompt and settings stay in the open window. To recover a lost reply, choose **Check last request** in the same tab and account. The updated WebOS runtime checks the job without resubmitting your prompt or reference. If the job is missing or expired, check Ledger before generating again. Closing the window does not cancel a submitted job.

## Graphics and recovery checks

On December 13, 2026, the interface passed isolated Chromium 141 checks on Intel UHD Graphics 620 at widths of 390 and 1366 CSS pixels and on SwiftShader software rendering at 390, 820 and 1366. Small screens used touch emulation. The browser displays the interface. A separate server handles generation. A paused server can prevent generation even on a browser with hardware acceleration.

The rehearsal used simulated prices, balances, job states and replies. It covered an unavailable service, insufficient balance, invalid input, a released hold, a lost response and reopening a pending request. It sent no paid requests. Real worker output, physical phones, assistive technology and real account charges still need verification.

The mock reply used an existing local icon. The signed-in Files picker was cancelled in the rehearsal. It did not save, share or transmit a reference image. There is no dedicated desktop agent command for generation.

A browser-native WebOS app inspired by EggLab’s PhotoCraft workflow. Open a PNG, JPEG or WebP reference, describe a change or a new image, compare the result with the reference, and export a PNG to account Files or the device. Images can be imported into PhotoCraft. Each window owns its reference and preview.

The browser entry is `app.mjs`. A static server serving this directory and `index.html` provides the standalone reference preview and PNG export. The WebOS desktop supplies account Files and the signed image operation. Rendering requires both a registered account and an installed GPU worker. A render never replaces its source file.

The backend runs the pinned FLUX.2-klein-4B Diffusers snapshot on a CUDA machine. The gateway accepts the existing WebOS signed request under resource `image-studio` and operation `image-render`. Set `WEBOS_IMAGE_RENDER_COMMAND` in the backend environment. The latter is an absolute executable path, typically a fixed restricted SSH command that runs `server/render.py` with the worker's virtual environment. It reads JSON from stdin and writes PNG bytes to stdout. The GPU host needs no public HTTP listener. Each account may have one outstanding compute job across its windows. Other accounts queue in FIFO order. The frontend only stores an image in account Files after an explicit save.

Set `IMAGE_STUDIO_LOW_VRAM=1` in the renderer environment to move model layers to CUDA sequentially when sharing a GPU. This uses the same pinned model and trades some speed for lower peak GPU memory.

Model source and terms are in the [FLUX.2-klein-4B model card](https://huggingface.co/black-forest-labs/FLUX.2-klein-4B). EggLab is the [workflow inspiration](https://github.com/YanNyeinHtet/EggLab).

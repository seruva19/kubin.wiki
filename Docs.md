### Disclaimer

There is no comprehensive documentation yet.
If you have questions, please feel free to open an issue or start a discussion.

### Alternative solutions

Other apps I am aware of that can be used to run Kandinsky locally:

* aiNodes Engine https://github.com/XmYx/ainodes-engine
* AI Runner https://github.com/Capsize-Games/airunner
* Kandinsky extension for Automatic1111 https://github.com/MMqd/kandinsky-for-automatic1111
* SD.Next https://github.com/vladmandic/automatic

### Installation and usage (manual)
(Windows 10, Python 3.10, PowerShell)
```
git clone https://github.com/seruva19/kubin
cd kubin
python -m venv venv
./venv/Scripts/Activate.ps1 # for powershell
call venv\Scripts\activate.bat # for command prompt
pip install -r requirements.txt
pip install -r diffusers/requirements.txt
python src/kubin.py
```
GUI then should be available at `http://127.0.0.1:7860/`
<br>
To update to latest version, use:
```
git pull
./venv/Scripts/Activate.ps1 # for powershell
call venv\Scripts\activate.bat # for command prompt
pip install -r requirements.txt
pip install -r diffusers/requirements.txt
```
Running on Metal GPUs (Apple) [instructions here](https://github.com/seruva19/kubin/pull/62)

### Installation and usage (scripts)
(With Python3.10 and Git installed)
* clone repo with `git clone https://github.com/seruva19/kubin`
* go to 'kubin' folder and run following scripts:

<table>
<tr>
<td></td>
<td><b>Windows</b></td>
<td><b>Linux</b></td>
</tr><tr></tr>
<tr>
<td>to install</td>
<td>install.bat</td>
<td>install.sh</td>
</tr><tr></tr>
<tr>
<td>to update</td>
<td>update.bat</td>
<td>update.sh</td>
</tr><tr></tr>
<tr>
<td>to launch</td>
<td>start.bat</td>
<td>start.sh</td>
</tr>
</table>

### Installation and usage (user-friendly)

COMING SOON 

### Common errors

If you are getting error _"RuntimeError: Attempting to deserialize object on a CUDA device but torch.cuda.is_available() is False. If you are running on a CPU-only machine, please use torch.load with map_location=torch.device('cpu') to map your storages to the CPU."_ on app first launch, chances are that CUDA version of PyTorch was not installed. In that case install it manually:

```
./venv/Scripts/Activate.ps1 # for powershell
call venv\Scripts\activate.bat # for command prompt
pip install torch==2.0.0+cu118 --index-url https://download.pytorch.org/whl/cu118
```

Or simply use scripts `install-torch.bat` or `install-torch.sh`.

### Diffusers

In latest version of the app diffusers pipeline is activated by default.
To change it, launch app with command argument --pipeline="native" or change pipeline in 'Settings/Options' tab.

### System requirements

At present, txt2img in 768x768 (the model's "native" resolution) consumes 9-10 Gb. If you have a GPU with 8 GB (or less), this is what you can try:
* Generate in a lower resolution
* Use cloud services (see notebooks)

* (kandinsky 2.1, torch < 2.0) Switch to diffusers pipeline and enable xFormers (in Settings UI), this should speed up inference and lower VRAM consumption. Medium VRAM usage is _expected_ to be slightly below 8 Gb (depends on GPU)

* (kandinsky 2.1, torch >= 2.0) Switch to diffusers pipeline, it will automatically apply built-in optimizations ([read here](https://huggingface.co/docs/diffusers/main/en/optimization/torch2.0)). Well, in theory.

* (kandinsky 2.1, more aggressive optimization of VRAM consumption but at cost of inference time, 3-4 times slower) Switch to diffusers pipeline and make sure the following optimizations (in Settings UI) are turned on:
  * Enable half precision weights
  * Enable sliced attention
  * Enable sequential CPU offload
  * Enable channels last memory format

That ensures medium VRAM consumption be around 6-7 Gb.

### Performance metrics (comparison)
Kandinsky 2.1, 768x768, 100 steps, p_sampler (for 'native' pipeline), ddim_sampler (for 'diffusers' pipeline), peak values given

<table>

<tr>
<td></td>
<td><b>T4<sup>1</sup></b></td>
<td><b>A100<sup>1</sup></b></td>
<td><b>RTX5000<sup>2</sup></b></td>
<td><b>A4000<sup>2</sup></b></td>
</tr><tr></tr>

<tr>
<td>native, it/s</td>
<td>1.71</td>
<td>12.67</td>
<td>4.41</td>
<td>4.61</td>
</tr><tr></tr>

<tr>
<td>native, VRAM usage, Gb</td>
<td>8.6</td>
<td>9.5</td>
<td>11.4</td>
<td>12.5</td>
</tr><tr></tr>

<tr>
<td>native, it/s (with FA)</td>
<td>3.24</td>
<td>15.97</td>
<td>6.38</td>
<td>6.61</td>
</tr><tr></tr>

<tr>
<td>native, VRAM usage, Gb (with FA)</td>
<td>9.4</td>
<td>9.7</td>
<td>9.8</td>
<td>10.6</td>
</tr><tr></tr>

<tr>
<td>diffusers, it/s<sup>3</sup></td>
<td>3.37</td>
<td>n/a</td>
<td>4.57</td>
<td>5.04</td>
</tr><tr></tr>

<tr>
<td>diffusers, VRAM usage, Gb</td>
<td>9.2</td>
<td>n/a</td>
<td>10.6</td>
<td>11.6</td>
</tr><tr></tr>

<tr>
<td>diffusers with xFormers<sup>4</sup>, it/s<sup>3</sup></td>
<td>3.32</td>
<td>n/a</td>
<td>7.04</td>
<td>7.47</td>
</tr><tr></tr>

<tr>
<td>diffusers with xFormers<sup>4</sup>, VRAM usage, Gb</td>
<td>9.2</td>
<td>n/a</td>
<td>7.87</td>
<td>7.9</td>
</tr><tr></tr>

<tr>
<td>diffusers with low VRAM optimizations, it/s<sup>3</sup></td>
<td>0.89</td>
<td>n/a</td>
<td>1.48</td>
<td>1.97</td>
</tr><tr></tr>

<tr>
<td>diffusers with low VRAM optimizations, VRAM usage, Gb</td>
<td>6.7</td>
<td>n/a</td>
<td>6.9</td>
<td>8.2</td>
</tr>

</table>

<sup>1</sup> tested with PyTorch 2.0

<sup>2</sup> tested with PyTorch 1.13.1

<sup>3</sup> for UNet model

<sup>4</sup> xFormers 0.0.20 for T4,  xFormers 0.0.16 for A4000/RTX5000

### FlashAttention

[FlashAttention](https://github.com/HazyResearch/flash-attention) will only be used for 'native' pipeline, and won't be activated for diffusers. 
Enabling it should speed up inference. Use:
```
./venv/Scripts/Activate.ps1 # for powershell
call venv\Scripts\activate.bat # for command prompt
pip install flash-attn
python src/kubin.py --flash-attention='use'
```

Building flash-attn from source might take a while (20-40 mins) and requires installation of CUDA Toolkit and VS Build Tools.

In colab precompiled wheels are used.

[It is reported](https://github.com/seruva19/kubin/discussions/14) to make possible 512x512 inference with RTX 3060 Ti.

Though it's better to use diffusers pipeline (and turn on optimizations) if you want to launch Kandinsky on a 8Gb GPU, because diffusers enable 768x768 inference without switching to shared memory. 

### Theme

[Gradio theme](https://gradio.app/theming-guide/) can be changed by setting 'theme' CLI argument (or through GUI, in 'Settings' tab).

<p>The default theme is 'default' (yep). 4 other are 'base', 'glass' , 'monochrome' and 'soft'. </p>

Dark mode can be forced (as in any other gradio app) by launching URL `http://127.0.0.1:7860/?__theme=dark`

### Developing extensions

COMING (NOT SO) SOON 

### Changelog

Won't be available until release of version 1.0. Before that, you may want to check [closed pull requests](https://github.com/seruva19/kubin/issues?q=is%3Apr+is%3Aclosed) to track features that are merged from dev branch to main.

### Credits and links

* Web interface: https://gradio.app/
* Kandinsky 2.x model weights: https://huggingface.co/ai-forever 
* Default styles list from: https://fusionbrain.ai/ 
* Diffusers Kandinsky pipeline: https://huggingface.co/docs/diffusers/main/en/api/pipelines/kandinsky
* Scripts for t2i, i2i, mix, inpaint, fine-tuning: https://github.com/ai-forever/Kandinsky-2
* Upscaling: https://github.com/ai-forever/Real-ESRGAN
* 3D model generation: https://github.com/openai/shap-e
* Mask extraction: https://github.com/facebookresearch/segment-anything
* Prompt interrogation: https://github.com/pharmapsychotic/clip-interrogator
* JS libraries: https://github.com/caroso1222/notyf, https://github.com/andreknieriem/simplelightbox
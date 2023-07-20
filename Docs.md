### Disclaimer

There is no comprehensive documentation yet.
If you have questions, please feel free to open an issue or start a discussion.

### Alternative solutions

Other apps I am aware of that can be used to run Kandinsky locally:

* aiNodes Engine https://github.com/XmYx/ainodes-engine
* AI Runner https://github.com/Capsize-Games/airunner
* Kandinsky extension for Automatic1111 https://github.com/MMqd/kandinsky-for-automatic1111
* SD.Next https://github.com/vladmandic/automatic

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
</tr><tr></tr>
<tr>
<td>to install pytorch (optional)</td>
<td>install-torch.bat</td>
<td>install-torch.sh</td>
</tr>
</table>

### Installation and usage (manual)
(Windows 10, Python 3.10, PowerShell)
```
git clone https://github.com/seruva19/kubin
cd kubin
python -m venv venv
./venv/Scripts/Activate.ps1 # for powershell
call venv\Scripts\activate.bat # for command prompt
pip install -r requirements.txt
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
```
Running on Metal GPUs (Apple) [instructions here](https://github.com/seruva19/kubin/pull/62)

### Installation and usage (user-friendly)

COMING SOON 

### Diffusers

In latest version of the app diffusers pipeline is activated by default.
To change it, launch app with command argument --pipeline="native" or change pipeline in 'Settings/Options' tab.

### System requirements

Full model does not fit into 8 Gb. If you have a GPU with 8 GB (or less), this is what you can try:
* Generate in a lower resolution
* Use cloud services (see notebooks)

* (only with kandinsky 2.2) Turn on 'Enable prior generation on CPU' in Settings|Diffusers tab, this will allow generation of 768x768 images with medium consumption of VRAM around 6 Gb (GTX 1070), but will increase prior phase of inference   

* (diffusers, 2.1) Make sure the following checkboxes are turned on:
  * Enable half precision weights
  * Enable sliced attention
  * Enable sequential CPU offload

That ensures medium VRAM consumption be around 6-7 Gb, but at cost of inference time (3-4 times slower).

### FlashAttention

[FlashAttention](https://github.com/HazyResearch/flash-attention) may only be used for 2.1 'native' pipeline, and won't be used with diffusers. 
Enabling it should speed up inference. Use:
```
./venv/Scripts/Activate.ps1 # for powershell
call venv\Scripts\activate.bat # for command prompt
pip install flash-attn
python src/kubin.py --flash-attention='use'
```

Building flash-attn from source might take a while (20-40 mins) and requires installation of CUDA Toolkit and VS Build Tools.

In colab precompiled wheels are used.

### xFormers

TODO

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
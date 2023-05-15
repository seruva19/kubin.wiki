### There is no comprehensive documentation yet, because codebase and modules structure has not been finalized (but soon it will be). If you have questions, please feel free to open an issue or start a discussion.
<br>

### Installation and usage (manual)
(Windows 10, Python 3.10, PowerShell)
```
git clone https://github.com/seruva19/kubin
cd kubin
python -m venv venv
./venv/Scripts/Activate.ps1
pip install -r requirements.txt
py src/kubin.py
```
GUI then should be available at http://127.0.0.1:7860/
<br>
To update to latest version, use:
```
git pull
pip install -r requirements.txt
```
To run on Metal GPUs (Apple), use command:
`python src/kubin.py --device mps` ([source](https://github.com/seruva19/kubin/pull/62))

### Installation and usage (scripts)
(With Python3.10 and Git installed)
* clone repo with `git clone https://github.com/seruva19/kubin`
* go to 'kubin' folder and run following scripts:

|             |Windows       |Linux        |
|-------------|--------------|-------------|
| to install  | install.bat  | install.sh  | 
| to update   | update.bat   | update.sh   |
| to run      | start.bat    | start.sh    |

### System requirements

At present, txt2img in 768x768 (the model's "native" resolution) consumes 9-10 GB. So, if you, like me, have a GPU with 8 GB (or less):
* Generate in a lower resolution
* Or use cloud services (notebooks)
* Or stay tuned for upcoming optimizations

### FlashAttention

To enable [FlashAttention](https://github.com/HazyResearch/flash-attention), which should speed up inference and (theoretically) lower VRAM consumption, you may try:
```
pip install flash-attn
py src/kubin.py --use-flash-attention
```

Building flash-attn from source might take a while (20-40 mins) and requires installation of CUDA Toolkit and VS Build Tools.

In colab precompiled wheels are used.

Some metrics (768x768, 100 steps, p_sampler):
|                          |T4              |A100             |RTX5000          |A4000            |
|:-------------------------|:--------------:|:---------------:|:---------------:|:---------------:|
| it/s                     | 1.71           | 12.67           | 4.41            | 4.61            |
| it/s (with FA)           | 3.24           | 15.97           | 6.38            | 6.61            |
| VRAM usage, Gb           | 8.6            | 9.5             | 11.36           | 12.48           |
| VRAM usage, Gb (with FA) | 9.4            | 9.7             | 9.76            | 10.56           |

I haven't tested it on a 8 Gb GPU (FlashAttention does not support Pascal, and I have GTX 1070). But [it is reported](https://github.com/seruva19/kubin/discussions/14) it makes possible to run Kandinsky for 512x512 inference with RTX 3060 Ti.

### CLI arguments

TODO

### Extensions

TODO

### Credits

TODO

### Notable links

* Official site of Kandinsky 2.1: https://fusionbrain.ai/
* Small Kandinsky web UI: https://github.com/adrianpuiu/kandinsky
* Runpod endpoint: https://docs.runpod.io/reference/kandinsky-21
* Notebook with unlimited mixing: https://github.com/Blucknote/Kandinsky-advanced-notebooks
* Advanced Kandinsky colab: https://colab.research.google.com/drive/18QU-dzz4HzUcXVgVxFP_Ck1qDutXOPrv
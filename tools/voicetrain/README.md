# Voice training for AudioUtilTTS

> **Platform note:** the training path here was tested on a Radeon RX 7900 XTX
> under Linux (Solus, with an Ubuntu 24.04 distrobox) using ROCm 7.2. It is
> specifically for AMD cards and Linux users. It may not work on NVIDIA cards
> or on Windows without additional modification. The NVIDIA and Windows
> paths are not tested with these changes.

Fine-tunes Kokoro on recordings of one speaker and exports a model folder the
plugin loads. Four commands: set up once, then prepare, train and export a
voice. The full guide is the docs page
[Training a Voice](https://crajjjj.github.io/AudioUtilTTS/authors/training-voices/).

Only train on a voice you have the right to use.

## What you need

- Windows with WSL 2 and a Linux distribution (`wsl --install -d Ubuntu`), or
  Linux itself
- An NVIDIA card; 16 GB was used, and stage one peaked at 9.2 GB
- Recordings of one speaker with the exact text of each clip

## From Windows

```powershell
.\voice.ps1 setup
.\voice.ps1 make -Name MyVoice -Clips D:\clips\myvoice -Out D:\voices
```

`make` is `prepare`, `train` and `export` in a row. Each can be run on its own:

```powershell
.\voice.ps1 prepare -Name MyVoice -Clips D:\clips\myvoice
.\voice.ps1 train   -Name MyVoice
.\voice.ps1 export  -Name MyVoice -Out D:\voices -VoiceTypes MaleNord,MaleGuard
.\voice.ps1 status
```

The result is `D:\voices\MyVoice`, to be copied into
`Data\SKSE\Plugins\AudioUtilTTS\models`, and `D:\voices\MyVoice-samples` to
listen to first.

## From Linux

```
bash voice.sh setup
bash voice.sh make MyVoice /path/to/clips /path/to/out MaleNord,MaleGuard
```

`bash voice.sh help` lists the commands and the settings.

### AMD GPUs (ROCm)

Setup installs the CUDA build of torch from PyPI unless told otherwise. On an
AMD card, give it a ROCm build of PyTorch first, for example:

```
TORCH_INDEX_URL=https://download.pytorch.org/whl/rocm7.2 bash voice.sh setup
```

Use the index for your ROCm version (see pytorch.org) and a stable release
that matches the pinned torch version. Setup checks the GPU with `torch.cuda`,
which a ROCm build also provides.

This path was run to the end on a Radeon RX 7900 XTX (24 GB) under ROCm 7.2,
with the following adjustments, all made by `voice.sh` itself:

- **One card.** Training uses only the first GPU (`HIP_VISIBLE_DEVICES` and
  `CUDA_VISIBLE_DEVICES` default to `0`). Stage two copies the model with
  RCCL when there are several cards, which crashed on a two-card machine.
- **Stage one is mel-only.** The discriminator gave NaN losses on this build,
  so `TMA_epoch` is set past the last epoch. Set `ADVERSARIAL=1` to keep the
  recipe's discriminator schedule.
- **No expandable-segments allocator.** The ROCm build crashed with it, so the
  training run leaves `PYTORCH_CUDA_ALLOC_CONF` empty.
- **LSTM dropout 0 in the duration encoder.** MIOpen could not compile the
  dropout kernel for it. With one layer the setting did nothing anyway.

The kit is tested on NVIDIA. The AMD path was verified with the run above and
has not been checked on other ROCm versions or cards.

## The clips folder

Audio files (wav, mp3, flac, ogg, m4a, opus, wma) of 1.5 to 12 seconds each,
and their text in one of two forms:

- `metadata.csv` in the folder, one line per clip: `file name|text`
- a `.txt` file with the same name beside each clip

Skyrim's own voice files (`.fuz`) can be turned into such a folder with
[fuzconvert](https://github.com/ShinaKoo/fuzconvert).

## Files

| File | Does |
|---|---|
| `voice.ps1` | Windows front end: turns paths into WSL ones and runs `voice.sh` |
| `voice.sh` | The four commands |
| `prepare.py` | Clips and text to 24 kHz audio, phonemes and the trainer's lists |
| `run_capped.py` | Runs a training script with the GPU memory capped |
| `export.py` | Checkpoint and voice to `model.onnx` and `voices.bin` |
| `speak.py` | Loads an exported folder the way the plugin does and speaks samples |
| `requirements-train.txt` | The training environment, at tested versions |

The training itself is the [kikiri-tts](https://github.com/semidark/kikiri-tts)
recipe (Apache 2.0), fetched by `setup` at a fixed commit. Nothing of it is
included here.

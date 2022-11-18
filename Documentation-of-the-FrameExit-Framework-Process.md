# What Is the FRAMEEXIT Framework?

![Breakdown of Method for FrameExit Framework](https://github.com/Qualcomm-AI-research/FrameExit)

The goal of the work is to achieve efficient action recognition in videos. The FrameExit framework adjusts the amount of computation based on the difficulty of the input, which can significantly reduce the computational requirements. More specifically, FrameExit is an efficient video recognition model that performs automatic early exiting by adjusting the computational budget on a per-video basis. This can significantly reduce the computational requirements when processing a video.

# Resources
* FrameExit: Conditional Early Exiting for Efficient Video Recognition: https://www.qualcomm.com/research/artificial-intelligence/ai-research/papers-with-code/paper-1
* FrameExit GitHub Repo: https://github.com/Qualcomm-AI-research/FrameExit

# Process & Possible Errors
FrameExit was last stably tested on Ubuntu 16, so some errors are to be expected. The following errors were encountered on Ubuntu 20.

`python3.9: can't open file '/home/six-path-sage/inference.py': [Errno 2] No such file or directory`

This line of code should remedy the situation;

`conda install torchvision -c pytorch`

Run the above line of code twice if the error persists.

Found this at this source; https://github.com/pytorch/pytorch/issues/12525

`checkpoint.init Downloads/FrameEXIT/FrameExit-main/resoources/checkpoints`
`Loading config @ 'config/activitynet_inference_2d.yml'`
  `Overwriting 'path_frame' from 'activitynet_v1.3/fps1_res350_hq/' to 'Downloads/FrameEXIT/FrameExit-main/config'.`
  `Overwriting 'init' from 'resources/checkpoints/activitynet_checkpoint_25gmac.pth' to 'Downloads/FrameEXIT/FrameExit-main/resoources/checkpoints'.`
`Traceback (most recent call last):`
  `File "/home/six-path-sage/Downloads/FrameEXIT/FrameExit-main/inference.py", line 149, in <module>`
    `fire.Fire(inference)`
  `File "/home/six-path-sage/anaconda3/lib/python3.9/site-packages/fire/core.py", line 138, in Fire`
    `component_trace = _Fire(component, args, parsed_flag_args, context, name)`
  `File "/home/six-path-sage/anaconda3/lib/python3.9/site-packages/fire/core.py", line 463, in _Fire`
    `component, remaining_args = _CallAndUpdateTrace(`
  `File "/home/six-path-sage/anaconda3/lib/python3.9/site-packages/fire/core.py", line 672, in _CallAndUpdateTrace`
    `component = fn(*varargs, **kwargs)`
  `File "/home/six-path-sage/Downloads/FrameEXIT/FrameExit-main/inference.py", line 84, in inference`
    `dataloader = get_dataloader(config.data)`
  `File "/home/six-path-sage/Downloads/FrameEXIT/FrameExit-main/dataset/dataset.py", line 25, in get_dataloader`
    `dataset = VideoLoader(`
  `File "/home/six-path-sage/Downloads/FrameEXIT/FrameExit-main/dataset/dataset.py", line 69, in __init__`
    `video_keys = [line.strip() for line in open(path_split, "r")]`
`FileNotFoundError: [Errno 2] No such file or directory: 'data/activitynet/split_val_v1.3.txt'`

The above error was solved by redownloading the GitHub repo via Git instead of a zip file.

`python3.9 Downloads/FrameExit/inference.py Downloads/FrameExit/config/activitynet_inference_2d.yml --data.path_frame Downloads/FrameExit/config --checkpoint.init Downloads/FrameExit/resources/checkpoints`

Yields the error as follows;

`FileNotFoundError: [Errno 2] No such file or directory: 'data/activitynet/split_val_v1.3.txt'`

The source for the solution was located here; https://github.com/Qualcomm-AI-research/FrameExit/issues/4

# Process of Using FFmpeg

Start by downloading FFmpeg for your system; https://ffmpeg.org/download.html

Download a video, I used a God of War video from YouTube via Y2Mate; https://en.y2mate.is/110/

I used this command to download every single frame from that video

`ffmpeg -i godofwar2018.mp4 -r 1/1 $ahhh%03d.bmp`

This can only be done if you first navigate to the directory where you downloaded the frames.
# Video Compression & Processing Utilities

A lightweight Python notebook to **compress high-resolution videos using H.265 (HEVC)** and **concatenate multiple MP4 video files into a single unified clip** with high-efficiency encoding.

---

## Features

* **HEVC (H.265) Compression:** Uses `ffmpeg` directly via `subprocess` to compress MP4 videos using the `libx265` codec, maintaining visual quality while significantly reducing file size.
* **Video Concatenation:** Merges multiple MP4 video clips in sequential order using `moviepy`.
* **Memory Efficient:** Employs `method="chain"` and explicit resource-cleanup routines (`clip.close()`) to keep RAM consumption low during video processing.

---

## Requirements

### Python Dependencies

Install the required library via pip:

```bash
pip install moviepy


System Requirements
FFmpeg must be installed on your system, added to your system environment variables (PATH), and built with libx265 support[cite: 1].

Usage Guide
1. Compress a Single Video (FFmpeg / H.265)
Compress videos using HEVC/H.265 encoding with a custom Constant Rate Factor (CRF) quality target[cite: 1].


import subprocess
import os

def compress_video_hevc(input_file, output_file, quality=25):
    command = [
        'ffmpeg',
        '-i', input_file,
        '-vcodec', 'libx265',
        '-crf', str(quality),
        '-preset', 'medium',
        '-c:a', 'aac',
        '-b:a', '128k', 
        output_file
    ]
    
    print(f"--- Processing: {input_file} ---")
    result = subprocess.run(command, capture_output=True, text=True)
    
    if result.returncode == 0:
        old_size = os.path.getsize(input_file) / (1024 * 1024)
        new_size = os.path.getsize(output_file) / (1024 * 1024)
        print(f"Original: {old_size:.2f} MB | Compressed: {new_size:.2f} MB")
    else:
        print("Error:", result.stderr)

# Example usage
compress_video_hevc("input_video.mp4", "output_compressed.mp4", quality=25)



2. Concatenate Multiple MP4 Videos (MoviePy)
Join multiple sequential video clips and export the final output using HEVC compression[cite: 1]:


from moviepy import VideoFileClip, concatenate_videoclips

def join_videos(video_paths, output_path):
    try:
        print("Loading video files...")
        clips = [VideoFileClip(p) for p in video_paths]

        print("Concatenating videos...")
        final_clip = concatenate_videoclips(clips, method="chain")
        
        print(f"Rendering final video to {output_path}...")
        final_clip.write_videofile(
            output_path, 
            codec="libx265", 
            audio_codec="aac",
            ffmpeg_params=["-crf", "24", "-preset", "medium"]
        )
        
        # Cleanup clips to release system memory
        for clip in clips:
            clip.close()
        final_clip.close()
        
        print("Success! Videos joined and compressed successfully.")
        
    except Exception as e:
        print(f"An error occurred: {e}")

# Example usage
video_files = [
    r"clip_1.mp4",
    r"clip_2.mp4",
    r"clip_3.mp4",
    r"clip_4.mp4"
]
join_videos(video_files, r"combined_output.mp4")


Recommended CRF Quality Settings
CRF Value           Quality / File SizeBalance
18 – 22             High quality / Larger file size
24 – 26             Optimal balance for academic, research, or presentation videos[cite: 1]
28+                 High compression / Smaller file size


License
This project is open-source and available under the MIT License.

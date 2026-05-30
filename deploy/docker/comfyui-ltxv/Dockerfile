FROM nvidia/cuda:12.4.1-cudnn-runtime-ubuntu22.04

ENV DEBIAN_FRONTEND=noninteractive
WORKDIR /ComfyUI

RUN apt-get update && apt-get install -y \
    git python3 python3-pip ffmpeg curl \
    && rm -rf /var/lib/apt/lists/*

RUN git clone https://github.com/comfyanonymous/ComfyUI.git /ComfyUI

RUN python3 -m pip install --upgrade pip \
    && python3 -m pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu124 \
    && python3 -m pip install -r requirements.txt

RUN git clone https://github.com/Lightricks/ComfyUI-LTXVideo.git custom_nodes/ComfyUI-LTXVideo \
    && git clone https://github.com/city96/ComfyUI-GGUF.git custom_nodes/ComfyUI-GGUF \
    && python3 -m pip install -r custom_nodes/ComfyUI-LTXVideo/requirements.txt \
    && python3 -m pip install -r custom_nodes/ComfyUI-GGUF/requirements.txt

EXPOSE 8188

CMD ["python3", "main.py", "--listen", "0.0.0.0", "--port", "8188"]

FROM --platform=linux/amd64 openvino/ubuntu22_runtime:2023.3.0

USER root

RUN apt-get update \
    && apt-get -y --no-install-recommends install python-is-python3 libxcb1 libgl1-mesa-glx \
    && rm -rf /var/lib/apt/lists/*

RUN mkdir -p /opt/nuclio/whl

RUN pip download --dest /opt/nuclio/whl msgpack nuclio-sdk

RUN pip install --no-cache-dir opencv-python-headless pillow pyyaml msgpack nuclio-sdk

COPY model_loader.py shared.py /opt/nuclio/common/openvino/

ENV PYTHONPATH=/opt/nuclio/common/openvino:$PYTHONPATH

USER root

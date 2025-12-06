sudo rm -rf /opt/opencv412
sudo mkdir -p /opt/opencv412
chmod +x OpenCV-4.12.0-396-g324d489e71-x86_64.sh
sudo ./OpenCV-4.12.0-396-g324d489e71-x86_64.sh --prefix=/opt/opencv412 --exclude-subdir

echo 'export LD_LIBRARY_PATH=/opt/opencv412/lib:$LD_LIBRARY_PATH' >> ~/.bashrc
source ~/.bashrc

ln -s /opt/opencv412/lib/python3.12/dist-packages/cv2 \
      venv/lib/python3.12/site-packages/cv2

ln -s /opt/opencv412/lib/python3.12/dist-packages/cv2 \
      ~/miniconda3/envs/py312/lib/python3.12/site-packages/cv2
      
sudo apt install libtbb-dev
pip install "numpy<2"

# conda python10

conda create -n py310 python=3.10 -y
conda activate py310


conda create -n py312 python=3.12 -y
conda activate py312

# wsl
wsl --exec /bin/bash --noprofile --norc
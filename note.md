git clone https://github.com/opencv/opencv.git
git clone https://github.com/opencv/opencv_contrib.git

cd ../opencv
mkdir build && cd build

rm -rf *
# v1
cmake \
    -D CMAKE_BUILD_TYPE=Release \
    -D CMAKE_INSTALL_PREFIX=~/opencv-install \
    -D OPENCV_EXTRA_MODULES_PATH=/opencv_build/opencv_contrib/modules \
    -D WITH_FFMPEG=ON \
    -D WITH_OPENJPEG=ON \
    -D BUILD_opencv_python3=ON \
    -D PYTHON3_EXECUTABLE=/usr/bin/python3 \
    ../opencv
# v2 standardlone
rm -rf *
cmake \
    -D CMAKE_BUILD_TYPE=Release \
    -D BUILD_SHARED_LIBS=OFF \
    -D CMAKE_INSTALL_PREFIX=~/opencv-install \
    -D OPENCV_EXTRA_MODULES_PATH=/opencv_build/opencv_contrib/modules \
    -D BUILD_opencv_python3=ON \
    -D PYTHON3_EXECUTABLE=/usr/bin/python3 \
    -D BUILD_TESTS=OFF \
    -D BUILD_PERF_TESTS=OFF \
    -D BUILD_EXAMPLES=OFF \
    -D WITH_FFMPEG=ON \
    -D WITH_OPENJPEG=ON \
    -D WITH_GSTREAMER=OFF \
    -D WITH_V4L=OFF \
    -D WITH_IPP=ON \
    -D WITH_TBB=ON \
    -D WITH_OPENCL=OFF \
    -D OPENCV_ENABLE_NONFREE=ON \
    ../opencv

make -j$(nproc)
make package
make install

<!-- cd python_loader
pip wheel . -->


cp /usr/lib/x86_64-linux-gnu/libavcodec.so*     /opencv_build/libs
cp /usr/lib/x86_64-linux-gnu/libavformat.so*    /opencv_build/libs
cp /usr/lib/x86_64-linux-gnu/libavutil.so*      /opencv_build/libs
cp /usr/lib/x86_64-linux-gnu/libswscale.so*     /opencv_build/libs
cp /usr/lib/x86_64-linux-gnu/libswresample.so*  /opencv_build/libs   


cp /usr/lib/x86_64-linux-gnu/libtiff.so*  /opencv_build/libs    
cp /usr/lib/x86_64-linux-gnu/libIlmImf*  /opencv_build/libs    
cp /usr/lib/x86_64-linux-gnu/libvpx*  /opencv_build/libs    
cp /usr/lib/x86_64-linux-gnu/libdav1d*  /opencv_build/libs    
cp /usr/lib/x86_64-linux-gnu/libcodec2*  /opencv_build/libs    
cp /usr/lib/x86_64-linux-gnu/libx264*  /opencv_build/libs    
cp /usr/lib/x86_64-linux-gnu/*  /opencv_build/libs    
cp /usr/lib/x86_64-linux-gnu/libcodec2.*  /opencv_build/libs    

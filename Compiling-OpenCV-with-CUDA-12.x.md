In order to run 3DI, OpenCV must be compiled with CUDA. We currently focus on CUDA 12.x, and it must be noted that not all OpenCV 4.x.y versions are compatible with CUDA 12.x. Instructions are for general guidance only -- you may need to do modifications for your specific needs (e.g., you may need different configuration options in Step 2 below).

Here we provide information for compiling OpenCV 4.8.1 with CUDA 12.2, which are a compatible pair. We tested this code with CUDA 12.2 and cuDNN 8.9.6. We assume that both of these are already installed, either in these exact versions or with versions compatible with OpenCV 4.8.1.

***Step 1:*** First, run the following piece of code to download and extract OpenCV:
```
OPENCV_VERSION=4.8.1
WORKING_DIR=${PWD}
cd "${WORKING_DIR}"
echo Working Directory is "${WORKING_DIR}"

# Download openvc
wget -O opencv.zip https://github.com/opencv/opencv/archive/$OPENCV_VERSION.zip

# Download openvc_contrib
wget -O opencv_contrib.zip https://github.com/opencv/opencv_contrib/archive/$OPENCV_VERSION.zip

# Extract opencv and opencv_contrib files
unzip opencv.zip
unzip opencv_contrib.zip
mv opencv-${OPENCV_VERSION} opencv
mv opencv_contrib-${OPENCV_VERSION} opencv_contrib
```

***Step 2:*** Then, configure OpenCV in a way that CUDA is supported. Make sure that the `CUDA_ARCH_BIN` parameter below is **compatible with your device**; see [this link](https://arnon.dk/matching-sm-architectures-arch-and-gencode-for-various-nvidia-cards/) for finding the right CUDA arch for your device (we set `CUDA_ARCH_BIN=6.1` for a GTX 1070, which has `compute_61` capability)
***
 CUDA arch with your GPU
```
mkdir -p build && cd build

# Configure

cmake -D CMAKE_INSTALL_PREFIX=/usr/local  -DBUILD_JPEG=ON -DBUILD_WEBP=ON -DBUILD_PNG=ON -DBUILD_TIFF=ON -DWITH_FFMPEG=ON \
-DOPENCV_EXTRA_MODULES_PATH=../opencv_contrib/modules -D WITH_TBB=ON -D ENABLE_FAST_MATH=1 -D CUDA_FAST_MATH=1 -D WITH_CUBLAS=1  \
-D WITH_CUDA=ON -D BUILD_opencv_cudacodec=OFF -D WITH_CUDNN=ON -D OPENCV_DNN_CUDA=ON -D CUDA_ARCH_BIN=6.1 -D WITH_V4L=ON -D WITH_QT=OFF \
-D WITH_FFMPEG=ON -D WITH_OPENGL=ON -D WITH_GSTREAMER=ON -D OPENCV_GENERATE_PKGCONFIG=ON -D OPENCV_PC_FILE_NAME=opencv.pc \
-D OPENCV_ENABLE_NONFREE=ON -D INSTALL_PYTHON_EXAMPLES=OFF -D INSTALL_C_EXAMPLES=OFF -D BUILD_EXAMPLES=OFF ../opencv -D CMAKE_CXX_STANDARD=14
```

***Step 3:*** Compile and install OpenCV
```
make -j 8 
sudo make install
```

***

# DEEPX Docker Image Local Build Guide (ARM aarch64)
> **Environment:** Verified on Ubuntu 20.04 (Rockchip RK3588, 8GB RAM)

## Prerequisites

### Required HW
- DEEPX NPU: DX-M1 or DX-H1 or DX-M1M
- ARM64 board with at least 8GB RAM

### Required SW
- Install Docker:
  ```bash
  curl -fsSL https://get.docker.com -o get-docker.sh
  sudo sh get-docker.sh
  sudo usermod -aG docker $USER
  reboot
  ```
- Required packages:
  ```bash
  sudo apt install dkms
  ```
  > Note: kernel-header must be installed

- Download required packages
  ```bash
  wget "https://cs.deepx.ai/_deepx_fae_archive/docker/docker-env-v2.1.0.tar.gz"
  ```

## Build

### Step 1. Extract the downloaded `docker-env-v2.1.0.tar.gz`
- Create a `dx-all-suite` directory and extract `docker-env-v2.1.0.tar.gz` to `dx-all-suite`
  ```bash
  mkdir -p ~/dx-all-suite
  tar xzvf docker-env-v2.1.0.tar.gz -C ~/dx-all-suite
  cd ~/dx-all-suite
  ```

### Step 2. Configure Swap Space (Prevent OOM)
- Create 8GB swap file to prevent Out-of-Memory during compilation
  ```bash
  sudo swapoff -a
  sudo rm -f /swapfile
  sudo fallocate -l 8G /swapfile
  sudo chmod 600 /swapfile
  sudo mkswap /swapfile
  sudo swapon /swapfile
  echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
  ```
- Verify
  ```bash
  free -h
  # Expected results:
  #   Swap:  8.0Gi
  ```
  > Note: On 8GB ARM boards, the default parallel compilation will cause system freeze due to OOM.

### Step 3. Modify Dockerfile to Limit Parallel Compilation
- Edit `docker/Dockerfile.dx-runtime`, add the following lines after `ENV PATH`:
  ```dockerfile
  ARG DEBIAN_FRONTEND=noninteractive
  ENV PATH="/usr/local/bin:${PATH}"

  # Limit parallel compilation to avoid OOM on low-memory systems
  ENV CMAKE_BUILD_PARALLEL_LEVEL=2
  ENV MAKEFLAGS="-j2"
  ```
  > Note: Adjust based on your system RAM:
  > - 8GB RAM: use `-j2` or `-j3`
  > - 12GB RAM: use `-j4`
  > - 16GB+ RAM: use `-j6` or `-j8`

### Step 4. Install NPU kernel driver
- Install NPU kernel driver
  ```bash
  sudo dpkg -i ~/dx-all-suite/dxrt-driver-dkms_1.8.0-2_all.deb
  ```
- Verify
  ```bash
  lsmod | grep dxrt
  # Expected results:
  #   dxrt_driver    53248  8
  #   dx_dma        495616  33  dxrt_driver
  ```

### Step 5. Build Docker Image
- Build the dx-runtime image (example: Ubuntu 20.04)
  ```bash
  sudo ./docker_build.sh --target=dx-runtime --ubuntu_version=20.04 --no-cache
  ```
- Available options:
  - `--ubuntu_version=18.04` / `20.04` / `22.04` / `24.04`
  - `--debian_version=11` / `12`
  - `--no-cache` - Clean build without cache

- Verify
  ```bash
  docker images | grep dx-runtime
  # Expected results:
  #   REPOSITORY   TAG            IMAGE ID       CREATED        SIZE
  #   dx-runtime   ubuntu-20.04   xxxxxxxxxxxx   5 minutes ago  4.7GB
  ```

### Step 6. Stop Host dxrtd Service
- Before running the container, stop the host dxrtd service
  ```bash
  sudo systemctl stop dxrt.service
  ```
  > Note: Only one dxrtd instance can run at a time. The container will start its own dxrtd service.

### Step 7. Run Docker Container
- Run the container using the provided script
  ```bash
  ./docker_run.sh --target=dx-runtime --ubuntu_version=20.04
  ```
- Verify
  ```bash
  docker ps
  # Expected results:
  #   CONTAINER ID   IMAGE                     COMMAND                  CREATED         STATUS         PORTS     NAMES
  #   c56979dc37a8   dx-runtime:ubuntu-20.04   "/usr/local/bin/dxrtd"   7 seconds ago   Up 6 seconds             dx-runtime-ubuntu-20.04
  ```

### Step 8. Flash the latest NPU FW image
- Update the NPU firmware to the latest version
  ```bash
  docker exec -i dx-runtime-ubuntu-20.04 bash -c 'dxrt-cli -u /deepx/workspace/dx_fw/m1/latest/mdot2/fw.bin'
  ```
- Verify
  ```bash
  docker exec -i dx-runtime-ubuntu-20.04 bash -c 'dxrt-cli -s | grep FW'
  # Expected results:
  #   * FW version : v2.4.0
  ```

## Usage

### Run models
- Example for testing models
  ```bash
  docker exec -i dx-runtime-ubuntu-20.04 bash -c 'run_model -m /deepx/workspace/res/models/models-2_1_0/YOLOV5S_1.dxnn'
  ```

### Enter the running container
- Open an interactive terminal inside the container
  ```bash
  docker exec -it dx-runtime-ubuntu-20.04 bash
  ```

### Stop Docker Container
- To stop and remove the container, run the termination script:
  ```bash
  ~/dx-all-suite/docker_down.sh --all
  ```

### Export Docker Image (Optional)
- Export the image for distribution to other machines
  ```bash
  docker save -o dx-runtime_ubuntu-20.04-aarch64.tar dx-runtime:ubuntu-20.04
  ```
- Load on target machine
  ```bash
  docker load -i dx-runtime_ubuntu-20.04-aarch64.tar
  ```

## Troubleshooting

### dxrtd Service Conflict - Host
- **Error:** `dxrtd (DX-RT Service) is already running on the HOST`
- **Solution:** Stop the host dxrtd service before running container
  ```bash
  sudo systemctl stop dxrt.service
  ```

### dxrtd Service Conflict - Container
- **Error:** `dxrtd is already running on the container 'dx-runtime-ubuntu-XX.XX'`
- **Solution:** Stop the existing container before starting a new one
  ```bash
  # Option 1: Stop specific container
  docker stop dx-runtime-ubuntu-20.04
  
  # Option 2: Stop all dx-runtime containers
  ~/dx-all-suite/docker_down.sh --all
  ```
  > Note: Only one dxrtd instance can run at a time across host and containers

### OOM During Compilation
- **Error:** System freezes during docker build
- **Solution:** Ensure Step 2 (Swap) and Step 3 (Parallel limit) are completed
  > Note: For 8GB RAM systems, use `-j2` or `-j3`. For 16GB+, use `-j4` or higher

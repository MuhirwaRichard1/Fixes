Your system is:

* OS: **Debian 12**
* Architecture: **ARM64 (aarch64)**
* Board: **Radxa ROCK 5C**

Important point ⚠️
**ROS 2 Humble Hawksbill** officially supports **Ubuntu 22.04**, not Debian 12.
So **APT installation will not work**, but **building from source works fine** on Debian.

Since you want ROS2 on your **SD card**, we will **build it directly on the SD card path**.

---

# 1️⃣ Mount and prepare your SD card

Check where the SD card is mounted:

```bash
lsblk
```

Example:

```
mmcblk1p1  /media/radxa/sdcard
```

Create ROS directory:

```bash
mkdir -p /media/radxa/sdcard/ros2_humble
cd /media/radxa/sdcard/ros2_humble
```

---

# 2️⃣ Install build tools

Install required packages:

```bash
sudo apt update
sudo apt install -y \
build-essential \
cmake \
git \
python3-colcon-common-extensions \
python3-vcstool \
python3-rosdep \
python3-pip \
python3-rosinstall-generator \
python3-empy \
python3-numpy \
python3-yaml \
libasio-dev \
libtinyxml2-dev
```

Initialize rosdep:

```bash
sudo rosdep init
rosdep update
```

---

# 3️⃣ Download ROS2 source

Create workspace:

```bash
mkdir src
```

Download repository list:

```bash
wget https://raw.githubusercontent.com/ros2/ros2/humble/ros2.repos
```

Import sources:

```bash
vcs import src < ros2.repos
```

---

# 4️⃣ Install dependencies

```bash
rosdep install --from-paths src --ignore-src -r -y
```

If some packages fail on Debian, run again ignoring them:

```bash
rosdep install --from-paths src --ignore-src -r -y --skip-keys="fastcdr rti-connext-dds-6.0.1"
```

---

# 5️⃣ Build ROS2 on the SD card

```bash
cd /media/radxa/sdcard/ros2_humble

colcon build \
  --merge-install \
  --install-base /media/radxa/sdcard/ros2_humble/install
```

This may take **1–3 hours** on ROCK 5C.

---

# 6️⃣ Source ROS2

Test it:

```bash
source /media/radxa/sdcard/ros2_humble/install/setup.bash
ros2 --help
```

To load automatically:

```bash
echo "source /media/radxa/sdcard/ros2_humble/install/setup.bash" >> ~/.bashrc
```

---

# ⚡ Recommended setup for ROCK 5C

A better setup for performance is:

* **ROS2 installed on SSD / NVMe**
* Workspaces on SD card

The **Radxa ROCK 5C** has very fast **PCIe NVMe**, which builds ROS **5–10× faster** than SD card.

---

✅ If you want, I can also show you:

* **The fastest way to install ROS2 Humble on ROCK 5C (30 minutes instead of 3 hours)**
* **How to install ROS2 using Docker on Debian 12**
* **How to build a minimal ROS2 (much smaller for SD cards)**

Just tell me. 🚀


From your `lsblk` output we can see:

* **System OS** is on `mmcblk0`
* **External SD card** is `mmcblk1`
* Your SD card is already mounted at **`/opt/ros`**

So your layout is:

| Device      | Purpose          | Mount      |
| ----------- | ---------------- | ---------- |
| `mmcblk0`   | Debian system    | `/`        |
| `mmcblk1p1` | External SD card | `/opt/ros` |

This is actually **perfect for installing ROS2** 👍 because ROS is usually placed inside `/opt/ros`.

We will install **ROS 2 Humble Hawksbill** directly into that SD card directory.

---

# 1️⃣ Go to the SD card workspace

```bash
cd /opt/ros
mkdir ros2_humble
cd ros2_humble
```

Create source folder:

```bash
mkdir src
```

---

# 2️⃣ Install build dependencies

```bash
sudo apt update
sudo apt install -y \
build-essential \
cmake \
git \
python3-colcon-common-extensions \
python3-vcstool \
python3-rosdep \
python3-rosinstall-generator \
python3-empy \
python3-numpy \
python3-yaml \
libasio-dev \
libtinyxml2-dev
```

Initialize rosdep:

```bash
sudo rosdep init
rosdep update
```

---

# 3️⃣ Download ROS2 Humble source

```bash
cd /opt/ros/ros2_humble
wget https://raw.githubusercontent.com/ros2/ros2/humble/ros2.repos
vcs import src < ros2.repos
```

---

# 4️⃣ Install dependencies

```bash
rosdep install --from-paths src --ignore-src -r -y
```

If Debian complains about some packages:

```bash
rosdep install --from-paths src --ignore-src -r -y --skip-keys="fastcdr rti-connext-dds-6.0.1"
```

---

# 5️⃣ Build ROS2 on the SD card

```bash
cd /opt/ros/ros2_humble

colcon build --merge-install
```

Build time on **Radxa ROCK 5C**:

* ~1–2 hours normally
* depends on SD card speed

---

# 6️⃣ Enable ROS2

Test:

```bash
source /opt/ros/ros2_humble/install/setup.bash
ros2 --help
```

Add to `.bashrc`:

```bash
echo "source /opt/ros/ros2_humble/install/setup.bash" >> ~/.bashrc
```

---

# 7️⃣ Test ROS2

Run:

```bash
ros2 run demo_nodes_cpp talker
```

Open another terminal:

```bash
ros2 run demo_nodes_cpp listener
```

You should see messages flowing.

---

# ⚡ Important performance tip

SD cards are slow for compilation.

Before building, run:

```bash
export MAKEFLAGS="-j4"
```

This speeds up the build.

---

✅ Your setup will be:

```
System:
/           -> Debian (mmcblk0)

External SD:
/opt/ros/ros2_humble
```

Clean and safe.

---

💡 If you want, I can also show you a **much faster way used on ROCK 5C**:

* Install **ROS2 Humble in only ~25 minutes**
* Prebuilt binaries for **ARM64 Debian**
* Uses **3× less storage**

Just tell me and I’ll guide you. 🚀


---
  Step 1: Set Locale

  echo -e "export LC_ALL=en_US.UTF-8\nexport LANG=en_US.UTF-8\n" >> $HOME/.bashrc
  source $HOME/.bashrc

  Step 2: Install Dependencies

  sudo apt-get update && sudo apt-get full-upgrade
  sudo apt-get install -y \
      python3-flake8-blind-except \
      python3-flake8-class-newline \
      python3-flake8-deprecated \
      python3-mypy \
      python3-pip \
      python3-pytest \
      python3-pytest-cov \
      python3-pytest-mock \
      python3-pytest-repeat \
      python3-pytest-rerunfailures \
      python3-pytest-runner \
      python3-pytest-timeout \
      python3-rosdep2 \
      python3-colcon-core \
      vcstool \
      build-essential

  Step 3: Create Workspace on Your SD Card

  Mount your SD card first (e.g., at /mnt/sdcard), then:
```bash
  mkdir -p /mnt/sdcard/ros2_humble/src
  cd /mnt/sdcard/ros2_humble
```
  Step 4: Download ROS2 Source
```bash
  wget https://raw.githubusercontent.com/ros2/ros2/humble/ros2.repos
  vcs import src < ros2.repos
```
  Note: The Radxa docs have a typo (svcs instead of vcs) — use vcs here.

  Step 5: Install ROS Dependencies
```bash
  sudo rosdep init
  rosdep update
  rosdep install --from-paths src --ignore-src -y --skip-keys "fastcdr rti-connext-dds-6.0.1 urdfdom_headers python3-vcstool"
```
  Step 6: Build (this will take a long time — 1-3+ hours on ARM)
```bash
  colcon build --symlink-install
```
  If you run out of memory, add --executor sequential or limit parallelism with MAKEFLAGS="-j2".

  Step 7: Source the Environment
```bash
  echo "source /mnt/sdcard/ros2_humble/install/setup.bash" >> $HOME/.bashrc
  source $HOME/.bashrc
```
  Step 8: Verify Installation

  In terminal 1:
  ```bash
  ros2 run demo_nodes_cpp talker
```
  In terminal 2:
  ```bash
  ros2 run demo_nodes_py listener
```
  ---
  Key things for your setup:
  - Make sure the SD card is mounted before you start and stays mounted — the build and runtime both depend on the path.
  - If you want the SD card auto-mounted on boot, add an entry to /etc/fstab using its UUID (blkid to find it).
  - The source line in .bashrc uses the hardcoded mount path, so keep it consistent.


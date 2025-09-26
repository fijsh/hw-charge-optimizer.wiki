These instructions are tested on [DietPi](https://dietpi.com/).

1. **Update your system:**
   ```bash
   sudo apt update
   sudo apt upgrade
   ```

2. **Download and install .NET 9 SDK and Runtime:**
    - Go to [https://dotnet.microsoft.com/en-us/download/dotnet/9.0](https://dotnet.microsoft.com/en-us/download/dotnet/9.0)
    - Download the ARM32 or ARM64 binaries for your Pi.
    - Example:
      ```bash
      wget https://download.visualstudio.microsoft.com/download/pr/your-dotnet9-arm.tar.gz
      mkdir -p $HOME/dotnet
      tar -xzf your-dotnet9-arm.tar.gz -C $HOME/dotnet
      ```
    - Add to your PATH (add to `.bashrc` for persistence):
      ```bash
      export DOTNET_ROOT=$HOME/dotnet
      export PATH=$PATH:$HOME/dotnet
      ```

3. **Verify installation:**
   ```bash
   dotnet --version
   ```

---

### Deploy Homewizard Battery Optimizer

1. **Clone or copy the repository to your Pi:**
   ```bash
   git clone https://github.com/fijsh/hw-charge-optimizer.git
   cd HWChargeOptimizer
   ```

2. **Publish the app:**
   ```bash
   dotnet publish -c Release -r linux-arm --self-contained false -o ./publish
   ```

3. App files *
   - Create a folder `/usr/local/bin/hwoc` and a folder `/usr/local/bin/hwoc/logs` on your Raspberry Pi
   - Copy the files from the Publish folder to `/usr/local/bin/hwoc` (make sure not to create the Publish folder, just copy the files)
   - Make sure the user your running app under has sufficient permissions to write files in the `logs` sub folder.

3. **Copy your configuration file (`appsettings.json`) to the `hwoc` directory.**

---

I use [WinScp](https://winscp.net/eng/index.php) to make a connection to my Raspberry Pi and copy the files.

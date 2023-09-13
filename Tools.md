# Install System
From the nix terminal run:

1. Enter the Nix Shell Git
```
nix-shell -p git
```

2. Clone this repo
```
git clone https://github.com/ChiropracticBender/nixos-htpc
```

3. Move into the tools directory
```
cd nixos-htpc/tools
```
4. Make install.sh executable.
```
sudo chmod +x install.sh
```

4. Run the update-core-temp
```
./install.sh
```

5. After First Installation
The install script can be located at;
```
cd /htpc-tools
```
You can run the script by typing;

```
cd /htpc-tools && ./install.sh
```

Use this to update to the bleeding edge repo updates. An update client will be made in the future.

# Upgrade-Repo.sh

This tool will wipe the HTPC directory, download the latest changes from GitHub and install them to your system. This is intended for testing purposes only. 

The upgrade repo script copies all content from the developers `/etc/nixos` configs and pushes them to;

`dev-htpc` - local development environment connected to GitHub.

`htpc` client environment.



# Linux Setup

## Python
```bash
sudo apt update
sudo apt install python3
sudo apt install python3.10-venv
python -m venv .venv
pip install cfn-lint
```

## Node, NPM, NVM
```bash
# Linux Setup
sudo apt install nodejs

# Install NPM
sudo apt install npm

# Download NVM installer script
curl -sL https://raw.githubusercontent.com/nvm-sh/nvm/v0.35.0/install.sh -o install_nvm.sh

# Run NVM installer. Based on your shell, use one of the following
bash install_nvm.sh
zsh install_nvm.sh

# Install the latest version of Node.js with NVM
nvm install --lts

# Set the default version of node used by the system
nvm alias default node
```

## AWS CLI v2
```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```
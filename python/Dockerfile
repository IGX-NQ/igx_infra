# Use ARM64-compatible base image for M4 Macs
FROM ubuntu:22.04

# Avoid interactive prompts during build
ENV DEBIAN_FRONTEND=noninteractive

# Install essential development tools
RUN apt-get update && apt-get install -y \
    build-essential \
    curl \
    wget \
    git \
    vim \
    nano \
    htop \
    tmux \
    zsh \
    sudo \
    ca-certificates \
    gnupg \
    lsb-release \
    apt-transport-https \
    software-properties-common \
    && rm -rf /var/lib/apt/lists/*

# Install Python with development headers and common tools
RUN apt-get update && apt-get install -y \
    python3 \
    python3-pip \
    python3-venv \
    python3-dev \
    python-is-python3 \
    && rm -rf /var/lib/apt/lists/*

# Upgrade pip and install commonly used Python packages
RUN python3 -m pip install --upgrade pip setuptools wheel poetry

# Install Docker CLI (for Docker-in-Docker if needed)
RUN curl -fsSL https://get.docker.com -o get-docker.sh && \
    sh get-docker.sh && \
    rm get-docker.sh

# Create development user
RUN useradd -m -s /bin/zsh -G sudo,docker developer && \
    echo "developer ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers.d/developer

# Install Oh My Zsh for better shell experience
RUN su - developer -c "sh -c 'curl -fsSL https://raw.github.com/robbyrussell/oh-my-zsh/master/tools/install.sh | bash'" || true

# Set working directory
WORKDIR /workspace

# Switch to development user
USER developer

# Set up shell
ENV SHELL=/bin/zsh

CMD ["/bin/zsh"]
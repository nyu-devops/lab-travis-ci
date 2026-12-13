# Image for a Python 3 development environment
# cspell: disable
FROM python:3.12-slim

# Add any tools that are needed beyond Python 3.12 like JRE 21 for SonarLint
RUN apt-get update && \
    apt-get install -y sudo git make zip tree curl wget jq openjdk-21-jre-headless && \
    apt-get autoremove -y && \
    apt-get clean -y

# Set JAVA_HOME based on architecture
ARG TARGETARCH
ENV JAVA_HOME=/usr/lib/jvm/java-21-openjdk-${TARGETARCH}

# Set up the Python development environment
WORKDIR /app
COPY requirements.txt .
RUN python -m pip install -U pip wheel && \
    pip install -r requirements.txt

# Use port 8000 because the default 5000 is not available on MacOS
ENV PORT=8000
EXPOSE $PORT

# Create a user for development
ARG USERNAME=devops
ARG USER_UID=1000
ARG USER_GID=$USER_UID

# Create the user with passwordless sudo privileges
RUN groupadd --gid $USER_GID $USERNAME && \
    useradd --uid $USER_UID --gid $USER_GID -m $USERNAME -s /bin/bash && \
    usermod -aG sudo $USERNAME && \
    echo $USERNAME ALL=\(root\) NOPASSWD:ALL > /etc/sudoers.d/$USERNAME && \
    chmod 0440 /etc/sudoers.d/$USERNAME

# Become a regular user
USER $USERNAME

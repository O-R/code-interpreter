FROM python:3.13
USER root
WORKDIR /root
ENV PIP_DEFAULT_TIMEOUT=100 PIP_DISABLE_PIP_VERSION_CHECK=1 PIP_NO_CACHE_DIR=1 JAVA_VERSION=11 JAVA_HOME=/usr/lib/jvm/jdk-${JAVA_VERSION} IJAVA_VERSION=1.3.0 R_VERSION=4.5.*
RUN apt-get update && DEBIAN_FRONTEND=noninteractive DEBCONF_NOWARNINGS=yes apt-get install -y build-essential curl git util-linux jq sudo fonts-noto-cjk ca-certificates
RUN curl -fsSL https://deb.nodesource.com/setup_20.x | bash -
RUN apt-get update && DEBIAN_FRONTEND=noninteractive DEBCONF_NOWARNINGS=yes apt-get install -y nodejs
COPY requirements.txt requirements.txt
RUN pip install --no-cache-dir -r requirements.txt
RUN ipython kernel install --name 'python3' --user
RUN npm install -g --unsafe-perm git+https://github.com/e2b-dev/ijavascript.git
RUN ijsinstall --install=global
COPY server .server
RUN python -m venv .server/.venv
RUN .server/.venv/bin/pip install --no-cache-dir -r .server/requirements.txt
COPY matplotlibrc .config/matplotlib/.matplotlibrc
COPY jupyter-healthcheck.sh .jupyter/jupyter-healthcheck.sh
RUN chmod +x .jupyter/jupyter-healthcheck.sh
COPY jupyter_server_config.py .jupyter/
RUN mkdir -p .ipython/profile_default/startup
COPY ipython_kernel_config.py .ipython/profile_default/
COPY startup_scripts .ipython/profile_default/startup
COPY start-up.sh .jupyter/start-up.sh
RUN chmod +x .jupyter/start-up.sh
RUN useradd -m user
RUN mkdir -p /home/user
RUN chown -R user:user /home/user
RUN echo 'user ALL=(ALL) NOPASSWD: ALL' >> /etc/sudoers
USER user
WORKDIR /home/user
ENTRYPOINT sudo --preserve-env=E2B_LOCAL /root/.jupyter/start-up.sh


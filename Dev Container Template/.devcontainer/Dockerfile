ARG UBUNTU_VERSION=26.04
ARG UV_VERSION=0.13.0

FROM ghcr.io/astral-sh/uv:${UV_VERSION} AS uv
FROM ubuntu:${UBUNTU_VERSION}

ARG DEBIAN_FRONTEND=noninteractive

# Optional components; any value other than "true" excludes one. Override with `build.args` in devcontainer.json
# or `--build-arg`. Dependent steps skip themselves with a SKIP message, so every combination builds.
ARG INSTALL_BUILD_ESSENTIAL=true
ARG INSTALL_DOCKER_CLI=true
ARG INSTALL_NODE=true
ARG INSTALL_PNPM=true
ARG INSTALL_RUST=false
ARG INSTALL_RUST_SRC=false
ARG INSTALL_UV_TOOLS=true
ARG INSTALL_JUPYTERLAB=false
ARG INSTALL_CLAUDE_CODE=true
ARG INSTALL_CODEBURN=true
ARG INSTALL_CAVEMAN=true
ARG INSTALL_GRAPHIFYY=true

# apt runs first so later changes don't rebuild it. docker-clean is removed so BuildKit cache mounts keep the .debs
# and apt lists (only lists/ is mounted: /var/lib/apt/extended_states must stay in the image for autoremove).
# Optional packages and their sizes: build-essential ~250 MB, nodejs+npm ~150-300 MB. With Rust and no
# build-essential, gcc + libc6-dev supply the linker; binutils is needed by pyinstaller at runtime.
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt/lists,sharing=locked \
    rm -f /etc/apt/apt.conf.d/docker-clean; \
    opt=""; \
    [ "$INSTALL_BUILD_ESSENTIAL" = true ] && opt="$opt build-essential"; \
    [ "$INSTALL_DOCKER_CLI" = true ] && opt="$opt docker-cli"; \
    [ "$INSTALL_NODE" = true ] && opt="$opt nodejs npm"; \
    [ "$INSTALL_RUST" = true ] && [ "$INSTALL_BUILD_ESSENTIAL" != true ] && opt="$opt gcc libc6-dev"; \
    [ "$INSTALL_UV_TOOLS" = true ] && opt="$opt binutils"; \
    apt-get update \
    && apt-get install -y --no-install-recommends \
         bash-completion \
         bat \
         btop \
         ca-certificates \
         curl \
         du-dust \
         eza \
         fd-find \
         fzf \
         gh \
         git \
         git-delta \
         jq \
         lazygit \
         less \
         nano \
         patch \
         procs \
         python3 \
         ripgrep \
         shellcheck \
         sudo \
         tmux \
         unzip \
         wget \
         zoxide \
         $opt

ARG USERNAME=ubuntu

COPY --from=uv /uv /uvx /usr/local/bin/

# Latest release binary for this arch; a failed download only warns
RUN case "$(uname -m)" in x86_64) A=x86_64;; aarch64) A=arm64;; *) A=;; esac; \
    tmp="$(mktemp -d)"; \
    { [ -n "$A" ] \
      && tag="$(curl -fsSL --retry 3 -o /dev/null -w '%{url_effective}' https://github.com/jesseduffield/lazydocker/releases/latest)" \
      && tag="${tag##*/}" \
      && case "$tag" in v[0-9]*) true;; *) false;; esac \
      && curl -fsSL --retry 3 -o "$tmp/ld.tar.gz" "https://github.com/jesseduffield/lazydocker/releases/download/${tag}/lazydocker_${tag#v}_Linux_${A}.tar.gz" \
      && tar -xzf "$tmp/ld.tar.gz" -C "$tmp" \
      && install -m 0755 "$tmp/lazydocker" /usr/local/bin/lazydocker; \
    } || echo "WARNING: lazydocker not installed" >&2; \
    rm -rf "$tmp"

# No password is set; set one after the container is running
RUN (id "$USERNAME" >/dev/null 2>&1 || useradd -m -s /bin/bash "$USERNAME") \
    && usermod -aG sudo "$USERNAME"

USER ${USERNAME}
WORKDIR /home/${USERNAME}

# User-owned npm prefix so global installs need no sudo; UV_PYTHON makes uv use the system python3
ENV NPM_CONFIG_PREFIX="/home/${USERNAME}/.npm-global" \
    PATH="/home/${USERNAME}/.npm-global/bin:/home/${USERNAME}/.cargo/bin:/home/${USERNAME}/.local/bin:${PATH}" \
    UV_PYTHON=/usr/bin/python3

RUN if [ "$INSTALL_PNPM" != true ]; then echo "SKIP pnpm"; \
    elif ! command -v npm >/dev/null; then echo "SKIP pnpm (npm not installed)"; \
    else npm install -g pnpm && npm cache clean --force; fi

# stable, minimal profile (~600-900 MB with components); the installer is saved to a file rather than piped to sh
RUN if [ "$INSTALL_RUST" = true ]; then \
      comps="clippy rust-analyzer rustfmt"; \
      if [ "$INSTALL_RUST_SRC" = true ]; then comps="$comps rust-src"; fi; \
      curl --proto '=https' --tlsv1.2 -fsS --retry 3 -o /tmp/rustup-init.sh https://sh.rustup.rs \
      && sh /tmp/rustup-init.sh --default-toolchain none -y \
      && rm /tmp/rustup-init.sh \
      && rustup toolchain install stable --profile minimal \
      && rustup default stable \
      && rustup component add $comps; \
    else echo "SKIP rust"; fi

# One tool per line, each in its own venv (~1-2 GB total; jupyterlab ~300-500 MB). Any failure fails the build.
RUN if [ "$INSTALL_UV_TOOLS" != true ]; then echo "SKIP uv tools"; exit 0; fi; \
    for t in \
      bandit \
      cookiecutter \
      invoke \
      ipython \
      jupyterlab \
      line_profiler \
      mkdocs \
      pipx \
      pre-commit \
      py-spy \
      pyinstaller \
      pytest \
      ruff \
      ty \
    ; do \
      if [ "$t" = jupyterlab ] && [ "$INSTALL_JUPYTERLAB" != true ]; then echo "SKIP jupyterlab"; continue; fi; \
      uv tool install --no-cache "$t" || exit 1; \
    done

# Claude Code is ~200-400 MB
RUN pkgs=""; \
    [ "$INSTALL_CLAUDE_CODE" = true ] && pkgs="$pkgs @anthropic-ai/claude-code"; \
    [ "$INSTALL_CODEBURN" = true ] && pkgs="$pkgs codeburn"; \
    if [ -z "$pkgs" ]; then echo "SKIP npm packages: none enabled"; \
    elif ! command -v npm >/dev/null; then echo "SKIP npm packages (npm not installed):$pkgs"; \
    else npm install -g $pkgs && npm cache clean --force; fi

# Requires Claude Code
RUN if [ "$INSTALL_CAVEMAN" = true ] && command -v claude >/dev/null; then \
      curl -fsSL --retry 3 -o /tmp/caveman-install.sh https://raw.githubusercontent.com/JuliusBrussee/caveman/main/install.sh \
      && bash /tmp/caveman-install.sh \
      && rm /tmp/caveman-install.sh; \
    else echo "SKIP caveman (disabled or claude not installed)"; fi

RUN if [ "$INSTALL_GRAPHIFYY" = true ]; then uv tool install --no-cache graphifyy; else echo "SKIP graphifyy"; fi

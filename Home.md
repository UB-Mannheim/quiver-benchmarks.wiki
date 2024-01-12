Welcome to the quiver-benchmarks wiki!

## Using quiver-benchmarks with podman

The current code uses `docker compose` which requires Docker Desktop.
Older versions of Docker worked with a separate `docker-compose`.
Therefore neither older versions of Docker nor `podman-compose` can be used without code modifications.

Luckily it is possible to add support for `podman` / `podman-compose`.
Branch https://github.com/UB-Mannheim/quiver-benchmarks/tree/fixes contains the necessary modifications.

### Install podman and podman-compose

`podman` is provided by Debian / Ubuntu, so simply install it:
```
apt install podman
```

`podman-compose` is also provided by Debian / Ubuntu, but too old
(see [Debian bug report](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1060666)).
Therefore get a newer version from PyPI and install it in a virtual environment:
```
python3 -m venv venv
source venv/bin/activate
pip install -U pip setuptools
pip install podman-compose
```

### Get quiver-benchmarks
Here the fork from UB Mannheim is used to get the required modifications for `podman`.
```
mkdir -p ~/src/github/OCR-D
cd ~/src/github/OCR-D
git clone --branch fixes https://github.com/UB-Mannheim/quiver-benchmark.git
cd quiver-benchmark
```

### Build container image
```
make build
```

### Start container app
```
make start
```

### Install ground truth data
```
make prepare-default-gt
```

This step currently fails to install any GT data from https://github.com/tboenig/
because the related repositories meanwhile have new incompatible releases.

Therefore that GT data must be installed manually using older releases:
```
cd gt
curl -Lo 16_frak_simple.zip https://github.com/tboenig/16_frak_simple/releases/download/v1.0.0/bagitDump-v79.zip
curl -Lo 17_frak_simple.zip https://github.com/tboenig/17_frak_simple/releases/download/v1.0.4/bagitDump-v16.zip
curl -Lo 17_frak_complex.zip https://github.com/tboenig/17_frak_complex/releases/download/v1.0.1/bagitDump-v10.zip
curl -Lo 18_frak_simple.zip https://github.com/tboenig/18_frak_simple/releases/download/v10/bagitDump-v10.zip
curl -Lo 18_frak_complex.zip https://github.com/tboenig/18_frak_complex/releases/download/v1.0.0/bagitDump-v11.zip
curl -Lo 19_frak_simple.zip https://github.com/tboenig/19_frak_simple/releases/download/v1.0.0/bagitDump-v10.zip
curl -Lo 16_ant_simple.zip https://github.com/tboenig/16_ant_simple/releases/download/v1.0.0/bagitDump-v11.zip
curl -Lo 16_ant_complex.zip  https://github.com/tboenig/16_ant_complex/releases/download/v1.0.11/bagitDump-v53.zip
curl -Lo 18_ant_simple.zip https://github.com/tboenig/18_ant_simple/releases/download/v1.0.0/bagitDump-v11.zip
curl -Lo 19_ant_simple.zip https://github.com/tboenig/19_ant_simple/releases/download/v1.1.5/bagitDump-v19.zip
curl -Lo 17_fontmix_simple.zip https://github.com/tboenig/17_fontmix_simple/releases/download/v1.0.0/bagitDump-v17.zip
curl -Lo 18_fontmix_complex.zip https://github.com/tboenig/18_fontmix_complex/releases/download/v1.0.0/bagitDump-v10.zip
cd ..
make prepare-default-gt
```

### Run the benchmark tests
```
make run
```

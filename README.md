<p align="center">
	<img src="https://img.shields.io/github/last-commit/joseevilasio/inception_42?color=%2312bab9&style=flat-square"/>
</p>

# Inception

#### Finished in: 2025-07-05

## About

Inception is a system administration project from 42 School. It builds a small web infrastructure from scratch with Docker Compose, using custom images instead of ready-made ones.

Three services run in separate containers on a private bridge network:

- **NGINX**: the only entry point, serving HTTPS on port 443 with a self-signed certificate.
- **WordPress**: the application, running behind NGINX.
- **MariaDB**: the database, reachable only from inside the network.

Data is kept in two bind-mounted volumes (site files and database), and passwords are passed to the containers as Docker secrets instead of environment variables.

## Build

Clone the repository: 
```shell
git clone https://github.com/joseevilasio/inception_42.git
```
Enter the cloned directory:
```shell
cd inception_42
```
Run `make` to compile the program:
```shell
make
```

> [!NOTE]
> The files in `secrets/` and `srcs/.env` hold demo credentials for a local environment only. They are not used anywhere else. Replace them with your own values before running this outside your machine.

## Usage

After `make`, open `https://<your DOMAIN_NAME>` in the browser. The domain is set in `srcs/.env` and must point to `127.0.0.1` in your `/etc/hosts`.

## The Norm

This project is written in accordance to the 42 School's "The Norm" (_Version 4_). To review the Norm, [click here](https://github.com/42School/norminette/blob/master/pdf/en.norm.pdf).

## Contributions

If you find any issues or have suggestions for improvements, please feel free to open an issue or submit a pull request.

### Message to students

If you are searching resources to learn more about your own cub3D, I encourage you to turn to your peers and the function manuals. Do not implement any code you do not understand and cannot code from scratch.



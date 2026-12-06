# K4YT3X's Hardened OpenSSH Server Configuration

A hardened [`sshd_config`](sshd_config) template for new OpenSSH servers. It favors modern cryptography over compatibility with older clients and gives you a starting point for deciding who can log in and what they can forward.

## Versioning

Each release is tagged with the upstream OpenSSH version it targets. For example, if you run OpenSSH 10.6, use the `10.6` tag. The [short URL](https://kt.ax/sshd) tracks `master` instead.

## Deployment

On a new system, replace the default server configuration with the template:

```sh
sudo curl -fL https://raw.githubusercontent.com/k4yt3x/sshd_config/refs/tags/10.6/sshd_config -o /etc/ssh/sshd_config
```

Edit `/etc/ssh/sshd_config` to suit the host, then generate any missing host keys, validate the configuration, and start or reload the service:

```sh
sudo ssh-keygen -A
sudo sshd -t && sudo systemctl reload-or-restart sshd
```

Use `ssh` instead of `sshd` if that is your distribution's service name.

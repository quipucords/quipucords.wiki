## Why can't I log in?

Upon first run, quipucords initializes an `admin` user with a password defined by an environment variable as long as the value is not in the blocklist (see `deploy/rejected_common_passwords.txt`).

If you are using the installer, it should have prompted you to set a password for that user upon first run. If you have lost the password, invoke these commands to change/reset the password and restart the containers:

```
quipucords-installer create-server-password
systemctl --user restart quipucords-app
```

If you are running quipucords directly (unsupported, for development purposes only), you need to set the `QUIPUCORDS_SERVER_PASSWORD` environment variable at first run, then the `admin` user's password will be set with its value.

For example, if you first start the server like this:

```
podman run -it --rm \
    -e QUIPUCORDS_SERVER_PASSWORD=mysupersecretpassword \
    -e QUIPUCORDS_DBMS=sqlite \
    -p 9999:443 \
    quay.io/quipucords/quipucords:latest
```

Then the `admin` user's password will be set to `mysupersecretpassword`.

If you **did not** set the `QUIPUCORDS_SERVER_PASSWORD` environment variable at first run, then quipucords automatically generated and set a random password for the `admin` user. This password is printed exactly _once_ to the server logs when it is randomly generated, and you should find and use that value. For example, with no password value set, you may see a message like this:

```
Created user admin with random password EMbTrHFNc9
```

## How do I change the admin user's password?

If you are using the installer, invoke these commands to change/reset the password and restart the containers:

```
quipucords-installer create-server-password
systemctl --user restart quipucords-app
```

If you are running quipucords directly (unsupported, for development purposes only), find your running quipucords server pod's name or container ID. For example, my container's ID is `8a62bc63b319`. Run the following command using your container's ID and your desired new password value set in the `QUIPUCORDS_SERVER_PASSWORD` environment variable:

```bash
podman exec \
    -e QUIPUCORDS_SERVER_PASSWORD=anevenbetterpassword \
    8a62bc63b319 \
    make server-set-superuser
```

That command should output a message like this:

```
User admin already exists, updated password
```

You should now be able to log in using the new password value `anevenbetterpassword`.

## Why am I blocked from trying to log in?

quipucords server blocks you from logging in after several subsequent failed login attempts. If you see a message like this after trying and failing to log in:

```
Account locked: too many login attempts. Please try again later.
```

...then you have triggered this protection, and you must wait up to _**one hour**_ before you can proceed.

As an administrator with access to the pods, you may `exec` a command in the quipucords server container to bypass this protection and reset the failure attempt counters. Find your running quipucords server pod's name or container ID. For example, my container's ID is `8a62bc63b319`. Run the following command using your container's ID:

```bash
podman exec \
    8a62bc63b319 \
    /opt/venv/bin/python quipucords/manage.py axes_reset
```

That command should output a message like this:

```
1 attempts removed.
```

You should now be able to try logging in again.

## How do I reach Quipucords from a different host?

You may need to open a firewall on whatever host is running the containers. If that host is RHEL/Fedora-like, try:

```sh
sudo firewall-cmd --permanent --add-port=9443/tcp
sudo firewall-cmd --reload
```
## Disclaimer

The troubleshooting notes in this document are "best effort" provided by the quipucords developers; they are not guaranteed to be accurate and up-to-date at the time you are reading them. We do not actively test and verify the contents of this page, and all commands should be treated carefully with that warning in mind.

## Upstream vs downstream (i.e. "Discovery")

The commands in these notes are specific to the upstream "quipucords" project. However, these notes should also generally apply to the downstream "discovery" fork. Just substitute `quipucords` with `discovery` in all commands and instructions, and they will probably just work.

## Why can't I log in?

Upon first run, quipucords initializes an `admin` user with a password defined by an environment variable as long as the value is not in the blocklist (see `deploy/rejected_common_passwords.txt`).

If you are using `quipucordsctl`, it should have prompted you to set a custom username and password upon first install. If you have lost either the username or password, invoke these commands to reset them and restart the containers:

```sh
quipucordsctl reset_admin_username
quipucordsctl reset_admin_password
systemctl --user restart quipucords-app
```

If you are running quipucords directly (unsupported, for development purposes only), you need to set the `QUIPUCORDS_SERVER_PASSWORD` environment variable at first run, then the `admin` user's password will be set with its value.

For example, if you first start the server like this:

```sh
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

If you are using `quipucordsctl`, invoke these commands to reset the username and password and restart the containers:

```sh
quipucordsctl reset_admin_username
quipucordsctl reset_admin_password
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

## Network scan fails to scan the host that's running quipucords. Help?

If you want to scan specifically _the host that is running quipucords_, you may need to add `host.containers.internal` to your source address list. This is a special value in most Podman/Docker containers that maps to the host running the container.

If you want to use the host's _actual IP address_, like `192.168.x.x`, you may run into some common but unfortunate network isolation issues that come with running containers, especially when they are rootless containers like ours. You would need to update the RHEL host's firewall to allow incoming traffic from the container's network interface to the RHEL host's SSH port.

Also, note that `127.0.0.1` and `localhost` are relative addresses, and when given to quipucords, they are instructions to scan _inside the worker container itself_ and not the host that is running the containers. Of course, this too will fail because the containers are not running `sshd`.

I (Brad) tried tinkering a bit to identify exactly what those firewall changes would be to support the "real" IP address, and, to be honest, I think it's a bad idea. I would instead strongly recommend the first solution: add `host.containers.internal` to the scan address list if you _really_ want to include the VM/host that's running quipucords. I verified that works with the containers installed in a RHEL 10 VM to scan that host RHEL 10 VM as a regular system.

## Why isn't quipucords starting?

We expect (and have verified through many forms of automated testing) that quipucords will start successfully after following the prescribed installation steps using `quipucordsctl` on a pristine/new RHEL10 system with network access to Red Hat's podman registry. If quipucords is not starting for you, first verify that you followed the installation steps correctly and that you are running them on a pristine/new RHEL10 system with appropriate network access (or you have manually pulled and loaded the necessary container images).

This section contains suggested commands to run while troubleshooting a failing quipucords server. These are not intended to be run in their entirely in the order posted.

Try turning it off and on again:

```sh
# It should be safe to rerun `install` at any time; it will preserve username/password you entered previously.
systemctl --user stop quipucords-app
quipucordsctl install
systemctl --user start quipucords-app
```

If that dose not help, try reinstalling, but be warned that `uninstall` will destroy your data:

```sh
systemctl --user stop quipucords-app
quipucordsctl uninstall
quipucordsctl install
systemctl --user start quipucords-app
```

Verify that quipucordsctl placed files and directories in the correct locations and have appropriate permissions/modes:

```sh
quipucordsctl check
```

Alternatively, check each path manually:

```sh
ls -l ~/.config/containers/systemd/ ~/.config/quipucords/env/ ~/.local/share/quipucords/ | awk '{print $1, $3, $4, $9}'
```

```
/home/brasmith/.config/containers/systemd/:
total
-rw-r--r--. brasmith brasmith quipucords-app.container
-rw-r--r--. brasmith brasmith quipucords-celery-worker.container
-rw-r--r--. brasmith brasmith quipucords-db.container
-rw-r--r--. brasmith brasmith quipucords.network
-rw-r--r--. brasmith brasmith quipucords-redis.container
-rw-r--r--. brasmith brasmith quipucords-server.container

/home/brasmith/.config/quipucords/env/:
total
-rw-r--r--. brasmith brasmith env-ansible.env
-rw-r--r--. brasmith brasmith env-app.env
-rw-r--r--. brasmith brasmith env-celery-worker.env
-rw-r--r--. brasmith brasmith env-db.env
-rw-r--r--. brasmith brasmith env-redis.env
-rw-r--r--. brasmith brasmith env-server.env

/home/brasmith/.local/share/quipucords/:
total
drwxr-xr-x. brasmith brasmith certs
drwxr-xr-x. brasmith brasmith data
drwxr-xr-x. brasmith brasmith db
drwxr-xr-x. brasmith brasmith log
drwxr-xr-x. brasmith brasmith sshkeys
```

Reload `systemd`, and verify that it is aware of the units:

```sh
systemctl --user daemon-reload
systemctl --no-pager --user --plain | grep '^quipucords'
```

```
quipucords-app.service             loaded active running   Quipucords App
quipucords-celery-worker.service   loaded active running   Quipucords Celery Worker
quipucords-db.service              loaded active running   PostgreSQL Database for Quipucords
quipucords-network.service         loaded active exited    quipucords-network.service
quipucords-redis.service           loaded active running   Redis for Quipucords
quipucords-server.service          loaded active running   Quipucords Server
```

Run `podman login registry.redhat.io`, and restart the services. quipucordsctl should have pulled images during the original `install` command, but the services may also pull container images at startup if they are missing, and that may fail if `podman` cannot reach the container registry.

```sh
systemctl --user daemon-reload
podman login registry.redhat.io
systemctl --user restart quipucords-app
```

Check the logs for any service that failed to start:

```sh
# quipucords-server is just an example; you may need to check others
systemctl --no-pager --user status quipucords-server
journalctl -t quipucords-server
```

List any related containers:

```sh
podman ps -a | grep quipucords
```

```
9ca526ad043e  registry.redhat.io/rhel9/redis-6:latest        run-redis             2 hours ago   Up 2 hours                          quipucords-redis
c61096e7142e  registry.redhat.io/rhel9/postgresql-15:latest  run-postgresql        2 hours ago   Up 2 hours                          quipucords-db
02e8304ac6c5  quay.io/quipucords/quipucords:latest           /bin/bash /deploy...  2 hours ago   Up 2 hours                          quipucords-server
82d6311c2537  quay.io/quipucords/quipucords:latest           /bin/sh -c /deplo...  2 hours ago   Up 2 hours                          quipucords-celery-worker
215e563ea979  quay.io/quipucords/quipucords-ui:latest        /bin/bash /opt/ap...  2 hours ago   Up 2 hours  0.0.0.0:9443->9443/tcp  quipucords-app
```

Check podman's logs for any problematic containers:

```sh
# quipucords-server is just an example; you may need to check others
podman logs quipucords-server
```

Try manually running a failed unit's command manually without `-d` to try to find where it may be failing. For example:

```sh
# quipucords-server is just an example; you may need to check others
systemctl --no-pager --user status quipucords-server | grep 'Process: [0-9]* ExecStart=' | cut -d '=' -f 2- | cut -d '(' -f 1 | sed 's/\s-d\s/ /'
```

If there was a problem starting `quipucords-server`, that command would return the following output on my local system which I could run manually to observe the failure directly:

```
/usr/bin/podman run --name=quipucords-server --cidfile=/run/user/1000/quipucords-server.cid --replace --rm --cgroups=split --network=systemd-quipucords --sdnotify=conmon --pids-limit 0 -v /home/brasmith/.local/share/quipucords/data:/var/data:z -v /home/brasmith/.local/share/quipucords/log:/var/log:z -v /home/brasmith/.local/share/quipucords/sshkeys:/sshkeys:z --expose=8000 --env-file /home/brasmith/.config/quipucords/env/env-db.env --env-file /home/brasmith/.config/quipucords/env/env-redis.env --env-file /home/brasmith/.config/quipucords/env/env-ansible.env --env-file /home/brasmith/.config/quipucords/env/env-server.env --secret quipucords-server-password,type=env,target=QUIPUCORDS_SERVER_PASSWORD --secret quipucords-django-secret-key,type=env,target=DJANGO_SECRET_KEY quay.io/quipucords/quipucords:latest
```

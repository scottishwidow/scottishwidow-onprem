# Nextcloud

Deployment and operation of the Nextcloud Service.

## Language

**Nextcloud Admin**:
The Nextcloud account that has administrator rights. It is for administration only and owns no user files.
_Avoid_: Admin, admin user, root

**Nextcloud User**:
A Nextcloud account that owns files and connects with the sync clients.
_Avoid_: Account, user, Admin User

**Pod Account**:
The Linux system account on the Host that runs the Nextcloud pod. It has no login shell and no sudo access. It is not a Nextcloud account and not the Admin User.
_Avoid_: Service user, system user, nextcloud user, service account

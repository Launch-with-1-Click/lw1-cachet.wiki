## Cachet

Cachet for AMI.

## Platform

- Amazon Linux 2015.09.1
- httpd 2.4.x
- php 5.6.x
- mysql 5.6.x

## Setup Instruction

First, visit by browser.

- https://${public_hostname}

Please fill box with your instnace_id and push `Next Step` to unlock.

![](./_images/Installation.jpg)

After unlock, you can continue setup with wizard.

![](./_images/Setup.jpg)

### Recommended Parameters

- Choose `APC(u)` to Cache Driver and Session Driver.

## Manage Service

### httpd process

```
service httpd (start|stop|status)
```

### mysql process

```
service mysqld (start|stop|status)
```

MySQL Admin Login: root / YOUR_INSTANCE_ID


## FAQ

### I met 500 error at `https://${public_hostname}/` after setup.

Cachet causes 500 error when it has no component. Please register something.

### I saw warning `[object Object]` daring installation.

This message is shown when your password is too weak. Please enter stronger password.

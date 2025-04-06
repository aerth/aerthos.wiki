after initial boot with persistence.. all 2fa/u2f/otp should work but login/sudo is not yet set up.

to setup u2f login/sudo, plug in the key and run as normal user
```
$ pamu2fcfg | sudo tee -a /etc/u2f_mappings
```

open a shell as root so you dont get locked out  `xfce4-terminal -x sudo tmux`

if everything breaks you can remove the pam.d modifications from that terminal window

then, make sure these lines exist as "first uncommented line" in each file
```bash
grep -rn u2f /etc/pam.d/
```
```
/etc/pam.d/login:5:auth sufficient pam_u2f.so authfile=/etc/u2f_mappings cue
/etc/pam.d/common-auth:17:auth sufficient pam_u2f.so authfile=/etc/u2f_mappings cue
```

modify contents of `/etc/sudoers.d/live`
(remove NOPASSWD word)
```
builder ALL=(ALL) ALL
```

then open new terminal and try `sudo whoami` (or similar) to test. you should see `Please touch the device.`


if it works, disable password logins and optionally, add root u2f

```
sudo usermod -p '!!' builder
sudo usermod -p '!!' root
sudo bash -c 'pamu2fcfg | tee -a /etc/u2f_mappings'
```

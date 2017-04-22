**New features**

- If WEB server not ready, USBphpTunnel finish and restarts after 20s: using ver. 1.1 it is possible to start MXQ with Arduino board plugged on USB.

- Running the test after 30-46 hours the MXQ frozen. As workaround added reboot (optional) every 24h.  _note: on update you must delete the_ /mnt/shell/emulated/0/USBphpTunnel/config.ini _file or edit it adding the reboot time or_ 'none'.

- Using the test program (sends data every 2s):
       - Delay from insert Arduino USB plug to save data: 8 sec.
       - Data blackout for reboot: 82 - 85 sec.
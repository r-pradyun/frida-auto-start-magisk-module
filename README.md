Frida AutoStart Magisk Module

1) Place the correct frida-server binary for your device ABI into /data/local/tmp/frida-server
   - Example ABIs: arm64 (aarch64) -> frida-server-15.2.1-android-arm64
   - Ensure ownership/permissions: chmod 755 /data/local/tmp/frida-server

2) Install this module:
   Option A (zip install): zip the module directory (module.prop, service.sh, README.md) and install via Magisk Manager -> Modules -> Install from storage, then reboot.
   Option B (manual): copy the module folder to /data/adb/modules/frida.autostart, ensure service.sh is executable, then reboot.

3) Verify after reboot:
   - Check process: pgrep -a frida-server
   - Check log: cat /data/local/tmp/frida-server.log
   - Check logcat: logcat -s frida-autostart

Troubleshooting:
 - If frida-server fails to start, check ABI mismatch, file permissions, and SELinux denials (dmesg or logcat).
 - If `setsid` not present on your device, the script falls back to `sh -c ... &`.
 - To stop frida-server manually: pkill -f /data/local/tmp/frida-server

Security:
 - Running frida-server exposes instrumentation on the device. Only use on devices you control.

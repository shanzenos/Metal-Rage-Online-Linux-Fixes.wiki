The following page contains information on all the fixes to get the game running on Linux via Proton


# System File Patches

## D3D9Drv.dll DxDiag skip
* "UD3D9RenderDevice::Init" calls DxDiag which crashes trying to load codecs (DirectShow/VfW)
* Patch sets `true` for (`mov al,1; ret 4`), so DxDiag gets skipped


## ZNetwork.dll socket release
* On Wine "FD_CLOSE" fails to run during account login, leaving the socket open.
* "Disconnect_Complete" Never runs on the server transition like it should when transitioning to the game server from login, so the client gets disconnected from the server.
* Patch: `0xF9772`, `75 08` → `90 90`

This sets `jnz` after `shutdown()` gets NOPed so the release path always runs.

Currently this patch works only on ProtonGE 8-3.




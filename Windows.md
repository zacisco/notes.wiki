# Activation
## Step by Step
1. [GVLK](https://learn.microsoft.com/ru-ru/windows-server/get-started/kms-client-activation-keys)
2. `slmgr /skms <kms server>`
3. KMS Server:
   * kms.digiboy.ir
   * corp-kms2.woshub.com:1688
4. `slmgr /ato`
5. `slmgr /dlv`*
## Change Edition
1. `DISM /Online /Get-TargetEditions`
2. `DISM /Online /Set-Edition:<edition from previous list> /ProductKey:<GVLK> /AcceptEula`
***

# Activation
## Step by Step
1. [GVLK](https://learn.microsoft.com/ru-ru/windows-server/get-started/kms-client-activation-keys)
2. Set product key `slmgr /ipk <GVLK>`
2. Set KMS server `slmgr /skms <kms server>`
3. KMS Server:
   * kms.digiboy.ir
   * corp-kms2.woshub.com:1688
   * kms.teevee.asia
4. Activate product `slmgr /ato`. You can make schedule task for reactivating every 180 days
5. Check activation `slmgr /dlv`
## Change Edition
1. `DISM /Online /Get-TargetEditions`
2. `DISM /Online /Set-Edition:<edition from previous list> /ProductKey:<GVLK> /AcceptEula`
## Helpful links
* [SLMGR](https://ab57.ru/cmdlist/slmgr.html)
***

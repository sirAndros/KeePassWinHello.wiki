# Some known issues with Windows Hello itself:

### Enabling some parts of Windows Hello For Business breaks the PIN which disables adding a fingerprint. More over, fingerprint would unlock the desktop even though Windows Hello was not completely working.

**Issues [#2](https://github.com/sirAndros/KeePassWinHello/issues/2) and [#17](https://github.com/sirAndros/KeePassWinHello/issues/17)**

Basically, for home PCs with Windows 10 Pro or Enterprise not connected to a domain and Active Directory, a user needs to enable Convenience PIN sign-in in Local Group Policy Editor, and disable Windows Hello for Business, since its [not used](https://docs.microsoft.com/en-us/windows/security/identity-protection/hello-for-business/hello-identity-verification) anyway. One must still add his fingerprint and Convenience PIN in Windows Settings - Sign-In Options. The PIN can be set as complex as Windows login password or the same, its entered after the fingerprint is not recognized 3 times. See [here](https://support.microsoft.com/en-us/help/3201940/can-t-configure-a-pin-when-convenience-pin-and-hello-for-business-poli) for details.

_Thanks to [rjt](https://github.com/rjt) and [sambul13](https://github.com/sambul13) for investigation._

***

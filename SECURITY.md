# Security

## Found a problem?

Please tell us privately first: open the [Security page](https://github.com/vohanapp/VOHAN/security) and click **Report a vulnerability**. Say what you did and what happened. Please don't post the details in public until it's fixed.

Only the newest version gets fixes.

## How VOHAN protects files

**Between two laptops with an up-to-date VOHAN**, files travel over TLS, the same kind of encryption websites use. It comes from OpenSSL, through Python. Each laptop makes its own certificate the first time. When two laptops connect with the code, they remember each other's certificate and a shared key. After that, VOHAN only talks to a laptop that has exactly that certificate.

**Phones and browsers aren't encrypted yet.** A browser shows a warning for a certificate it doesn't know, and a laptop on your own Wi-Fi can't get one it does know. Use a Wi-Fi you trust.

**The code** has 6 letters and numbers and is new every time VOHAN starts. Without it, nobody can see or open what you share.

**Updates** that come from another laptop are checked before they're installed. The setup file must carry a signature made with our private key (RSA, 3072 bits, SHA-256). If it doesn't match, VOHAN won't install it.

## About the blue Windows box

VOHAN's setup file doesn't have a paid Windows signing certificate yet, so Windows warns about it. Only download it from [our website](https://vohanapp.github.io) or the [Releases page](https://github.com/vohanapp/VOHAN/releases). GitHub shows a SHA-256 number beside the file there. To check your copy, run this in PowerShell and compare the two:

    Get-FileHash "$HOME\Downloads\VOHAN-Setup.exe"

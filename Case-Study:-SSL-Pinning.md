# Bypassing SSL Pinning on Non-Jailbroken iOS Device / App

As someone who likes to poke around iOS and its apps, one very important source of information and method to understand the app and its functions is to view the network communications. However, because all the new security measures developers put in to secure the app (i.e. SSL Pinning) we now need to find a way around that.

The following is a walkthrough showing how to bypass SSL Pinning against an iOS that I have come to love to hate.

Scene: The iOS app has been decrypted, modified, resigned and repackaged using _resign_, and loaded onto my iOS 10.1b3 device. Burp proxy is running on my laptop and my iOS device wifi HTTP Proxy has been configured to point to my laptop.

1. Start my app with the following command
  * `ios-deploy -b /Users/vincent/Desktop/ios/resign/build/Debug-iphoneos/resign.app -m`
2. Frida is loaded with the ssl_killswitch.js script
  * `frida -U --load=/Users/vincent/Desktop/swizzlerv2/frida_hooks/ssl_killswitch.js Gadget`




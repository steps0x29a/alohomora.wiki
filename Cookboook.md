# Cookbook
Welcome to the `alohomora` cookbook.

This page showcases some things you can do with `alohomora`, always trying to put the examples in context with some scenario. Of course, those scenarios are constructed.

## L.I.E. - Little implanted evil
OK, let's say you have implanted something like a Raspberry Pi Zero W into a target's premises. You have provided it with a mobile internet connection and now you want to crack the target's WiFi. You fire up something to obtain the handshake and write it to a PCAP file (let's say `/home/user/handshake.pcap`).
You then run `alohomora` in server mode, pointing it to `/home/user/handshake.pcap`:

    ./alohomora --server --verbose --target /home/user/handshake.pcap

A Raspberry Pi Zero W does not have that much computing power, but your army of willing clients has (you have those, right?). Connect as many clients as you can to your implanted Pi0w and wait...

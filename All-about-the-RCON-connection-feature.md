DemoMan is able to send commands to TF2 through the [RCON](https://developer.valvesoftware.com/w/index.php?title=Source_RCON_Protocol) (Remote CONsole) protocol.

## What commands does DemoMan send?
DemoMan only sends the following commands to TF2:
- `echo`: to see if the connection works, DemoMan sends an `echo` command every five seconds. This is used to display the RCON status in the sidebar.
- `playdemo`: to instruct TF2 to start playing a specific demo

## How does this work?
For RCON to work, TF2 needs to be running and started with specific [launch options][^1].

These tell TF2 to start listening for RCON commands on a certain port, protected by a certain password.

## How do I set up RCON?
- In DemoMan, click on the RCON indicator on the top bar.
- Click on "Set up RCON"
- Copy the launch options
- In steam, add these to the launch options of TF2 ([how?][^1])
- Start TF2

The indicator should now display "Connected".


[^1]: https://help.steampowered.com/en/faqs/view/7D01-D2DD-D75E-2955
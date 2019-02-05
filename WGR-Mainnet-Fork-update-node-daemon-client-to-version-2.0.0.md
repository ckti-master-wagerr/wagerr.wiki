Occasionally on the WGR coin network, it is necessary to update the clients (wallets) - as the code progresses there are general updates, but occasionally it is mandatory.

With the release of version 2.0.0 of the client, daemon versions on the network need updating*

Follow the steps as below to update your version to the latest on GitHub (being version 2.0.2):

Backup the wallet.dat file / private keys (recommended)<br>

End the current wagerr daemon process `./wagerr-cli stop`<br><br>
Remove old wgr directory `rm -rf wagerr`<br><br>
Clone Wagerr repo: `git clone https://github.com/wagerr/wagerr`<br><br>
Enter the wagerr directory `cd wagerr`<br>

Enter the following to begin the compilation process<br>

`./autogen.sh`<br>
`./configure`<br>
`make`<br>
<br>
Once compilation is complete enter the src directory to access waggerd<br>
`cd src`<br><br>
Start the wagerr daemon `./wagerrd`<br>
<br>
If you are running the desktop client, just update from https://github.com/wagerr/wagerr/releases (remembering to backup your wallet.dat AND private keys - [https://wagerr.zendesk.com/hc/en-us/articles/360001309872-How-to-backup-and-restore-Wagerr-dat-and-private-keys](https://wagerr.zendesk.com/hc/en-us/articles/360001309872-How-to-backup-and-restore-Wagerr-dat-and-private-keys)

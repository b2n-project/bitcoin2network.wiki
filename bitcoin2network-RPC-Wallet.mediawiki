bitcoin2network RPC Wallet is an HTTP server which provides JSON 2.0 RPC interface for bitcoin2network payment operations and address management. bitcoin2network RPC Wallet allows you to accept incoming payments, generate an address for each user via bitcoin2network RPC Wallet JSON RPC API and much more. [[RPC Wallet API]] page contains a detailed description of every method. 

== Download bitcoin2network RPC Wallet ==
 
To start the integration process you should first download bitcoin2network RPC Wallet, you can find it here: https://github.com/b2n-project/bitcoin2network/releases/v2.1.0/

You may also build RPC Wallet from source code: https://github.com/b2n-project/bitcoin2network/

== Generate a new wallet ==

To start using RPC wallet you must first generate a container. The container file is the only file that stores all data required to run your service. It contains user addresses and private keys required to operate them. Make sure to backup this file regularly.

To generate a new container you should run the following command:

 $ ./walletd --container-file=<mycontainer> --container-password=<mypass> --generate-container

where: 
* '''<mycontainer>''' is the container file name and a path to it (relative or absolute); the path is optional in this argument, specifying only a container's name will result in a new file located in the same folder as RPC Wallet
* '''<mypass>''' is a secret password for the new wallet file. Whichever you like;
* '''--generate-container''' option tells RPC wallet to generate container file and exit.

Note: if '''<mycontainer>''' exists bitcoin2network RPC Wallet will show you the notification and will ask you to provide a different name.

If the operation was successful you will get a corresponding message with your new bitcoin2network address. At the same time, bitcoin2network RPC Wallet will save your container on the local disk (in the same folder where bitcoin2network RPC Wallet is located) and shut down.

== Start bitcoin2network RPC Wallet ==

There are two ways to start bitcoin2network RPC Wallet: 

=== Start with a remote connection to the Daemon ===

The remote connection allows you to bind your bitcoin2network RPC Wallet to a remote bitcoin2network daemon (bitcoin2networkd). You may establish bitcoin2network daemon on both local and remote machines and connect to. Such type of connection allows you to start bitcoin2network RPC Wallet on a relatively slow machine while the heavy loaded daemon is going to work on a separate powerful server. 

* For local daemons use localhost or 127.0.0.1 as an IP address.
* For remote daemons specify the remote daemon's IP address.

Default bitcoin2network daemon port=19636 and RPC port=19635. 

Use the following command to start bitcoin2network RPC Wallet with a remote connection: 

 $ ./walletd --container-file=<mycontainer> --container-password=<mypass> --daemon-address=<remote_ip> --daemon-port=19636

Note: bitcoin2network daemon (bitcoin2networkd) should be running at the moment RPC wallet is starting in a remote connection mode.

Note: bitcoin2network RPC Wallet will still provide some functionality even if Daemon server fails. For example, you will be able to generate addresses for your users.

=== Start as in-process node ===

You can also start bitcoin2network RPC Wallet with an in-process node. This allows you to start RPC Wallet out-of-box with no external daemon required. You will get a fully functional node for bitcoin2network network inside bitcoin2network RPC Wallet. You don't have to download or install anything besides bitcoin2network RPC Wallet. This approach will help reduce the overheads required for infrastructure maintenance.

Use the following command to start bitcoin2network RPC Wallet with an in-process node

 $ ./walletd --container-file=<mycontainer> --container-password=<mypass> --local

=== Configure bitcoin2network RPC Wallet ===

To configure RPC wallet you can use both command line and config file. Config file allows you to configure your settings only once and use "--config" option further. The command below launches bitcoin2network RPC Wallet with a specific config file:

 $ ./walletd --config=/home/Downloads/myconfig.conf

To get help on available options run:

 $ ./walletd -h

Please note, bitcoin2network RPC Wallet config file may consist only of these options:

{| cellspacing="0" cellpadding="5" border="1"
! Option
! Description
! Config Example
! Console Example
|-
| bind-address
| Address to bind bitcoin2network RPC Wallet to: Default value is 0.0.0.0
| bind-address = 127.0.0.1
| --bind-address=127.0.0.1
|-
| bind-port
| Port to bind bitcoin2network RPC Wallet to: Default value is 19070
| bind-port = 19070
| --bind-port=19070
|-
| daemon-address
| bitcoin2network daemon (bitcoin2networkd) address for remote daemon connection infrastructure
| daemon-address = 127.0.0.1
| --daemon-address=127.0.0.1
|- 
| daemon-port
| bitcoin2network daemon (bitcoin2networkd) port for remote daemon connection infrastructure. Default bitcoin2network daemon port is 19636
| daemon-port = 19636
| --daemon-port=19636
|-
| container-file
| '''Mandatory'''. Your container's file name
| container-file = mycontainer
| --container-file=mycontainer
|-
| container-password
| '''Mandatory'''. Your container's password
| container-password = mypassword
| --container-password=mypassword
|- 
| log-file
| A name of log file that you want to use for logging. Default is walletd.log
| log-file = mylog.log
| --log-file=mylog.log
|- 
| server-root
| Working directory that you wish to use for bitcoin2network RPC Wallet. Default is current working directory.
| server-root = /home/Downloads/RPCWallet
| --server-root=/home/Downloads/RPCWallet
|-
| log-level
| Level of logging. The default is 1. 
| log-level = 2
| --log-level=2
|-
| testnet
| Allows you to run bitcoin2network RPC Wallet in testnet. 
| testnet = no
| --testnet=no
|-
| local
| Option that allows you to start bitcoin2network RPC Wallet as an in-process node
| local
| --local
|}


Here's an example of a config file:

 $ cat rpc_wallet.conf 
 container-file = mycontainer
 container-password = mypassword
 daemon-port = 19636
 bind-port = 19070
 testnet = no

You may specify bitcoin2network config directly through console arguments. Here's the same example as above in console: 

 ./walletd --container-file=mycontainer --container-password=mypassword --daemon-port=19636 --bind-port=19070 --testnet=no

Note: config file's path is relative to current working directory, not server root.

Note: options "container-file" and "container-password" should ALWAYS be set (in either command line or config file mode).

Note: "container-file" and "log-file" options are relative to "server-root". "server-root" default is the current working directory.

== Run bitcoin2network RPC Wallet ==

bitcoin2network RPC wallet can be started in both daemon and console modes. 

* '''Daemon mode''' - bitcoin2network RPC Wallet is launched in the background, while you can continue to work with a console window. 

* '''Console mode''' - bitcoin2network RPC Wallet is launched and prints log messages on the screen.

bitcoin2network RPC wallet starts in console mode by default.

=== Start as daemon (UNIX only) ===

To start RPC wallet as daemon just set "--daemon" (or short "-d") option.

 ./walletd --container-file=mycontainer --container-password=mypassword --daemon

Note: it's a common practice for daemons to set server root directory. 

Server root is the directory where RPC Wallet stores all its files. All relative paths in RPC Wallet configuration are relative to the server root directory.

=== Start as service (Windows only) ===

To run RPC wallet as a service on Windows you have to do the following:

1. Create a config file and place it in the same directory as your RPC wallet's executable resides in. 

A note for Windows Users: In case the server root in config file is not specified all paths should be ABSOLUTE. If you set server root you can use relative paths (relative to your server root);

2. Register your bitcoin2network RPC Wallet as a service. To do so, run the following command as an ADMINISTRATOR:

 walletd.exe --register-service

3. After you see the message about successful service registration you can run it in your Services panel.

=== Uninstall service (Windows only) ===

If you want to delete RPC wallet you have to unregister windows service first (if you have registered it before). Run as an ADMINISTRATOR:

 walletd.exe --unregister-service

== bitcoin2network RPC Wallet JSON RPC API ==

bitcoin2network RPC Wallet API allows you to create addresses for your users, accept and send transactions and much more. 

Detailed description for every bitcoin2network RPC Wallet API method can be found here: [[RPC Wallet API]]


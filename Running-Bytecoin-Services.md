## Design notes

bitcoin2network is split into two separate services - `bitcoin2networkd` and `walletd`. This is a direct consequence of the anonymity concept bitcoin2network is built upon.

`bitcoin2networkd` service is responsible for P2P connections and consensus, it can assemble transactions into blocks, check transactions validity, synchronize and grow blockchain, but it cannot look inside transactions to see transfers between addresses, because this requires access to user secrets (wallet) to do so. 

Here comes `walletd` that is designed to work with user wallet being run with a wallet file as a mandatory argument. After getting the chain of blocks from `bitcoin2networkd`, `walletd` sifts through all transactions with wallet keys to see transfers from and to addresses stored in that wallet file. 

Though this separation is perfect, the most common case is running `bitcoin2networkd` and `walletd` on the same computer at the same time. That's why `walletd` has a local copy of `bitcoin2networkd` *built-in*. If you run `walletd` without `--bitcoin2networkd-remote-address=<ip:port>` parameter, it will run in-process `bitcoin2networkd` while `walletd` itself is running. If you run `walletd` with `--bitcoin2networkd-remote-address=<ip:port>`, it will try to connect to external `bitcoin2networkd` running at the given remote address.

You cannot have several `bitcoin2networkd`s running on the same machine, because `bitcoin2networkd` requires exclusive access to blockchain database stored in bitcoin2network data folder. (kind-of exception is running one for mainnet and one for testnet, this works because there is separate bitcoin2network data folder for testnet)

In the meantime, you can have as many `walletd`s running as you need, but the same wallet file (actually, wallet file with the same view key) cannot be open by more than one `walletd`. This is because `walletd` requires exclusive access to wallet cache database with a name derived from wallet file view key, stored in bitcoin2network data folder.

Security notice: If you operate large sums of money, you should always run `bitcoin2networkd` in separate process, so that potential attacks exploiting security vulnerabilities in p2p network code will not get access to address space where wallet keys are stored.

Note about secrets on the command line: `walletd` requires wallet password and HTTP basic authentication parameters to be used by JSON API. It expects them from the standard input (typed by user after launching) because secrets on a command line are the security risk. So, if you wish to run `walletd` from a script without user interaction, you should run it like this:
* On Linux and Mac OSX
  ```
  $ echo -e "<wallet_password>\n<http_user>:<http_password>" | ./walletd <other parameters>
  ```
* On Windows
  ```
  C:\> (echo <wallet_password> & echo <http_user>:<http_password>) | ./walletd <other parameters>
  ```
* On Windows, if wallet password is empty, we need special syntax to echo empty line
  ```
  C:\> (echo( & echo <http_user>:<http_password>) | ./walletd <other parameters>
  ```

## Handy examples

Running a single `walletd` with built-in `bitcoin2networkd` and default parameters:
```
$ ./walletd --wallet-file=<file>
```

Running a single `walletd` with external `bitcoin2networkd` on the same machine (in beta you can only use `127.0.0.1` instead of `localhost`):
```
$ ./bitcoin2networkd
$ ./walletd --wallet-file=<file> --bitcoin2networkd-remote-address=127.0.0.1:19635
```

Running a single `walletd` with external `bitcoin2networkd` on a different machine (if not using https, you can only use IP-address):
```
$ ./bitcoin2networkd
$ ./walletd --wallet-file=<file> --bitcoin2networkd-remote-address=137.28.14.69:19635
```

Running two `walletd`s with external `bitcoin2networkd` on the same machine:
```
$ ./bitcoin2networkd
$ ./walletd --wallet-file=<file1> --bitcoin2networkd-remote-address=127.0.0.1:19635
$ ./walletd --wallet-file=<file2> --walletd-bind-address=127.0.0.1:8071 --bitcoin2networkd-remote-address=127.0.0.1:19635
```
We had to specify different bind port for accessing second `walletd`, because port `19070` is already used by first `walletd`.

We can check them both in GUI wallet, selecting "Connect to remote `walletd`" command in Wallet menu, and typing
`127.0.0.1:19070` or `127.0.0.1:8071` to connect to each of running `walletd`s.

Running `walletd` with external `bitcoin2networkd` on a remote server via https (when using https, you can only use full DNS name):
```
$ ./walletd --wallet-file=<file> --bitcoin2networkd-remote-address=https://node123.amazon.com:8091
```
On your server, you should run `bitcoin2networkd` normally with Nginx HTTPS proxy (or amazon load balancer) configured with a valid certificate (https://letsencrypt.org is a popular option), listening on port `8091` and redirecting requests to `bitcoin2networkd` that listens on port `19635`.
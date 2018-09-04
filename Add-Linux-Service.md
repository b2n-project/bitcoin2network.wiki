# Create Linux service to start bitcoin2networkd

On this page, you will find instructions to run bitcoin2networkd with JSON PRC as Linux service. We use Ubuntu server 16.04 x64, but these instructions can be applied to any of the Linux versions with small changes.

1. Download latest Linux version of bitcoin2network:

```
wget http://explorer.bitcoin2.network/download/B2N_CLI_Linux_v2.1.0.zip
```

2. Unpack it to directory _/opt/b2n/_:

```
sudo mkdir /opt/b2n/
sudo mkdir /opt/b2n/.bitcoin2network
sudo unzip B2N_CLI_Linux_v2.1.0.zip -d /opt/b2n/
chmod +x /opt/b2n/
sudo rm B2N_CLI_Linux_v2.1.0.zip
```

3. You should pre-download blockchain bootstrap to speed-up process:

```
cd /opt/b2n/.bitcoin2network
wget http://explorer.bitcoin2.network/download/b2n-blockchain.zip
sudo unzip b2n-blockchain.zip -d /opt/b2n/.bitcoin2network
sudo rm b2n-blockchain.zip
```
Start b2n daemon and wait for SYNCHRONIZED OK.

```
cd /opt/b2n/ && ./bitcoin2networkd --data-dir=/opt/b2n/.bitcoin2network
```
After that, stop it via entering `exit` inside daemon session.


4. To start service we will use user _b2n_, so lets create it and manage permissions:

```
sudo useradd b2n
sudo groupadd b2n
sudo usermod -a -G b2n b2n
sudo chgrp -R b2n /opt/b2n/ /opt/b2n/.bitcoin2network
sudo chmod -R 770 /opt/b2n/ /opt/b2n/.bitcoin2network
```

5. Create a log file and add permission to write it:

```
sudo touch /var/log/bitcoin2networkd
sudo chgrp -R b2n /var/log/bitcoin2networkd
sudo chmod -R 770 /var/log/bitcoin2networkd
```

6. Lets check if everything is ok. Try to run daemon with _b2n_ user permission:

```
sudo -u b2n /opt/b2n/bitcoin2networkd --data-dir=/opt/b2n/.bitcoin2network --log-file=/var/log/bitcoin2networkd --enable-cors=* --enable_blockexplorer --rpc-bind-ip=0.0.0.0 --rpc-bind-port=19635 --fee-address=btc2fh8Xw8MCxxbHbUUaMF1j2QCrmGi9XD25XXHmLUkAZpADy5YUvyjexKouni5hstYHJxA9XhgSiGwgKjJdbfuz4pYVZF4CPay
```

If you encounter errors, you could run b2n node with debug:
```
sudo -u b2n /opt/b2n/bitcoin2networkd --data-dir=/opt/b2n/.bitcoin2network --enable-cors=*  --enable_blockexplorer --rpc-bind-ip=0.0.0.0 --rpc-bind-port=19635 --log-level=4 --fee-address=btc2fh8Xw8MCxxbHbUUaMF1j2QCrmGi9XD25XXHmLUkAZpADy5YUvyjexKouni5hstYHJxA9XhgSiGwgKjJdbfuz4pYVZF4CPay
```
Do not forget to change address to your wallet!
Stop it via entering `exit` inside daemon session.

7. To autostart _bitcoin2networkd_ daemon, we need to create a service file in _/etc/systemd/system_:

```
nano /etc/systemd/system/bitcoin2networkd.service
```

```
[Unit]
Description=bitcoin2networkd
Documentation=https://bitcoin2.network
After=syslog.target

[Service]
User=b2n
ExecStart=/opt/b2n/bitcoin2networkd --data-dir=/opt/b2n/.bitcoin2network --log-file=/var/log/bitcoin2networkd --enable-cors=*  --enable_blockexplorer --rpc-bind-ip=0.0.0.0 --rpc-bind-port=19635 --fee-address=btc2fh8Xw8MCxxbHbUUaMF1j2QCrmGi9XD25XXHmLUkAZpADy5YUvyjexKouni5hstYHJxA9XhgSiGwgKjJdbfuz4pYVZF4CPay
SuccessExitStatus=143

[Install]
WantedBy=multi-user.target
```

**Do not forget to replace the address to your own b2n wallet address!**

8. Run service:

```
sudo systemctl daemon-reload
sudo systemctl enable bitcoin2networkd.service
sudo systemctl start bitcoin2networkd.service
```

9. To check service status:

```
systemctl status bitcoin2networkd.service
```

```
● bitcoin2networkd.service - bitcoin2networkd
   Loaded: loaded (/etc/systemd/system/bitcoin2networkd.service; enabled; vendor preset: enabled)
   Active: active (running) since Sun 2018-01-07 10:44:28 EET; 48min ago
     Docs: http://b2n.io
 Main PID: 14788 (bitcoin2networkd)
   CGroup: /system.slice/bitcoin2networkd.service
           └─14788 /opt/b2n/bitcoin2networkd --data-dir=/opt/b2n/.bitcoin2network --log-file=/var/log/bitcoin2networkd --rpc-bi
lines 1-7/7 (END)
```

Check your B2N Masternode from a browser:
http://YOUR.B2N.NODE.IP:19635/feeaddress
http://YOUR.B2N.NODE.IP:19635/getinfo

You should see something like
```
{"fee_address":"btc2fh8Xw8MCxxbHbUUaMF1j2QCrmGi9XD25XXHmLUkAZpADy5YUvyjexKouni5hstYHJxA9XhgSiGwgKjJdbfuz4pYVZF4CPay","status":"OK"}
```
and
```
{"alt_blocks_count":18,"difficulty":19434292,"grey_peerlist_size":348,"height":98429,"incoming_connections_count":8,"last_known_block_index":98426,"outgoing_connections_count":7,"status":"OK","tx_count":72019,"tx_pool_size":12,"white_peerlist_size":135}
```
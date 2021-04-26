# HOW-TO: Cold Deploy Server step-by-step


## Part 7: Mail encryption and additional DNS record setup

This part basically deals with avoiding being flagged as spam. This implies a two-fold type of work:

- _on the DNS,_ having a certified SSL domain (with an SPF record on the DNS) plus all additional DNS records as possible (MX, DMARC, a valid reverse DNS, ...) to improve the server identity;
- _on the host,_ sending out emails with valid header fields (possibly including DKIM signature, TSL encryption, "reply-to", ...).

When this is done, the MTA server can be considered as "ready to send". Only then comes the final part where we'll tie together the back-end applications (running inside containers) with the actual mail server on the host -- but this will be dealt with in part 8.



## Avoid being flagged as "spam", at a glance

First of all, use an external service as [Mail tester](https://www.mail-tester.com/) before sending out actual e-mails -- even if it's for testing purposes.

Proceed in order:

1. DNS: Make sure a correct `SPF` record is present in the setup.

2. DNS: Use an `MX` record to set the mail server

3. Postfix/host: add `DKIM` signature to verify host authenticity

4. DNS: add a TXT `DMARC` record after setting SPF & DKIM

5. Postfix/host: setup rDNS lookup

6. Postfix/host: Make sure the "reply-to" field of any outgoing email is coherent with the sender domain to minimize the risk of being flagged as spam.

All points above will follow with a dedicated section -- except the last one, which is expanded it its [dedicated chapter](HOWTO-coldsetup-08_mta_container_link), which will deal with linking the actual MTA with the running containers using a transport service (`ssmtp`, which may alter the "reply-to" field).

At the end, remember to check the host for possible returned messages due to spam filters: `sudo cat /var/log/mail.log`


---


## 1. Create SPF TXT DNS Record

**References:**

- [How To use an SPF Record to Prevent Spoofing & Improve E-mail Reliability](https://www.digitalocean.com/community/tutorials/how-to-use-an-spf-record-to-prevent-spoofing-improve-e-mail-reliability)


The **SPF** (Sender Policy Framework) record specifies which hosts or IP addresses are allowed to send emails on behalf of a domain.

In your DNS management interface, create a new `TXT` record like the one below.

| _Type_ | _Host_ | _Value_ |
|---|---|---|
| `TXT` | `@` | `"v=spf1 ip4:<SERVER_IPv4> ip6:<SERVER_IPv6_ONLY_IF_USED> ~all"` |

Use the actual server's IPv4 address. Add also the IPv6 address if used.

(Don't rely on a `google-site-verification` token as in [this procedure](https://cloud.google.com/identity/docs/verify-domain-txt) unless a Google Workgroups Admin account is available for the project.)


---


## 2. MX DNS Record

**References:**

- [Email DNS records](https://www.rackaid.com/blog/email-dns-records/).
- [What Is An MX Record? What Is The Correct Syntax For MX Records? What Is Priority?](https://kb.smarshmail.com/Article/35498)

In your DNS management interface, create a new dedicated `MX` record like the one below.

```txt
MX  @ (master-goggles.org)  master-goggles.org 10 14400
```

This will create a simple mail server entry, telling others that the mail protocol is handled directly by `master-goggles.org`.


---


## 3. OpenDKIM: DomainKeys Identified Mail Milter

**References:**

- [Set Up Postfix Send-Only SMTP Server for Multiple Domains on Ubuntu](https://www.linuxbabe.com/mail-server/postfix-send-only-multiple-domains-ubuntu)
- [How To Install and Configure DKIM with Postfix on Debian Wheezy](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-dkim-with-postfix-on-debian-wheezy) _(warning: this is a bit old)_
- [How to set up DKIM & SPF](https://www.linuxbabe.com/mail-server/setting-up-dkim-and-spf)


```bash
$> sudo apt-get install opendkim opendkim-tools

# add postfix user to opendkim group:
$> sudo adduser postfix opendkim

$> sudo vi /etc/opendkim.conf
```

Uncomment the following line and replace `simple` with `relaxed/simple`. Change the mode from `sv` to `s`, because there’s no inbound email to verify signature.

```conf
Canonicalization     relaxed/simple
Mode                 s
SubDomains           no

# Add the following lines at the end of this file. (On Ubuntu 18.04, the UserID is already set to opendkim):

#OpenDKIM user
# Remember to add user postfix to group opendkim
UserID             opendkim

# Map domains in From addresses to keys used to sign messages
KeyTable           refile:/etc/opendkim/key.table
SigningTable       refile:/etc/opendkim/signing.table

# A set of internal hosts whose mail should be signed
InternalHosts       /etc/opendkim/trusted.hosts
```


---


### Create Signing Table, key Table and Trusted Hosts File

Create a directory structure for OpenDKIM.

```bash
$> sudo mkdir /etc/opendkim
$> sudo mkdir /etc/opendkim/keys
```

Change owner from root to opendkim and make sure only opendkim user can read and write to the keys directory.

```bash
$> sudo chown -R opendkim:opendkim /etc/opendkim
$> sudo chmod go-rw /etc/opendkim/keys
```

Create the signing table.

```bash
$> sudo vi /etc/opendkim/signing.table
```

Add the following line:

```
*@example.com     sendonly._domainkey.example.com
```

This means that if the `From:` header in a message contains `example.com`, then it shall use the "sendonly" DKIM selector. You can change "sendonly" to your preferred DKIM selector name (for instance, "`noreply`") and it should be unique in your DNS.

Save and close the file; then create the key table.

```bash
sudo vi /etc/opendkim/key.table
```

Add the following line:

```
sendonly._domainkey.example.com    example.com:sendonly:/etc/opendkim/keys/example.com/sendonly.private
```

This means that for the "sendonly" DKIM selector, it shall use the private key saved in `/etc/opendkim/keys/example.com/sendonly.private` to sign the email.

Save and close the file. Next, create the trusted hosts file.

```bash
sudo vi /etc/opendkim/trusted.hosts
```

Add the following lines to the newly created file.

```
127.0.0.1
localhost

*.example.com
```

Messages coming from the above IP address ranges and domains will be trusted and signed.

Possibly, add also the Docker gateway subnet (`172.0.0.0/8`) to the trusted host table of `opendkim` if there will be Docker containers connecting to Postfix via `ssmtp`.

(This is the case for master-goggles.org)


---


### Generate Private/Public Keypair

We need to generate a private key to sign outgoing emails and a public key for receiving SMTP servers to verify the DKIM signature. The resulting public key shall then be published inside the DNS records.

Create a separate folder for the domain.

```bash
sudo mkdir /etc/opendkim/keys/example.com
```

Generate keys using `opendkim-genkey tool`.

```bash
sudo opendkim-genkey -b 2048 -d example.com -D /etc/opendkim/keys/example.com -s sendonly -v
```

Options:
- `-b`: bits for the key
- `-d`: domain name
- `-D`: directory where the keys will be stored
- `-s`: selector name

Once the command is executed, the private key will be saved in `sendonly.private` and `sendonly.txt` will be the `TXT` record that contains public key.

Make `opendkim` as the owner of the private key.

```bash
sudo chown opendkim:opendkim /etc/opendkim/keys/example.com/sendonly.private
```


---


### Add Public Key in DNS Records

Display the public key:

```bash
$> sudo cat /etc/opendkim/keys/example.com/sendonly.txt
```

The string after the `p` parameter from the resulting output is the public key.

In your DNS manager, create a `TXT` record for the second domain.

Enter `sendonly._domainkey` in the Name field.

Copy everything in the parentheses and paste into the value field.

```
noreply._domainkey	IN	TXT	( "v=DKIM1; h=sha256; k=rsa; p=<ACTUAL_SHA256_VALUE>" )  ; ----- DKIM key noreply for master-goggles.org
```

=>

```
v=DKIM1; h=sha256; k=rsa; p=<ACTUAL_SHA256_VALUE>
```

Delete all existing double quotes. (You can paste it into a text editor first, delete all double quotes, the copy it to your DNS manager. Your DNS manager may require you to delete other invalid characters, such as carriage returns which will surely be present.)

| _Type_ | _Name_ | _Value_ | _TTL_ |
| --- | --- | --- | --- |
| `TXT` | `sendonly._domainkey` | `v=DKIM1;h=sha256;k=rsa;p=...` | Auto |

Once the DNS record is published, enter the following command on your Ubuntu server to test your key:

```bash
$> sudo opendkim-testkey -d example.com -s sendonly -vvv

Key OK
```

For `master-goggles.org`:

```bash
$> sudo opendkim-testkey -d master-goggles.org -s noreply -vvv
```

An output like "`key not secure`" may imply that DNSSEC isn't fully enabled on the domain.
The most important part should be a "`Key OK`" at the end.


Checking the full chain of trust may be a little contrived. See [Validate DNSSEC using `dig` from the command line](https://www.cyberciti.biz/faq/unix-linux-test-and-validate-dnssec-using-dig-command-line/) for more info.


For a simple, quick positive check do a `dig +dnssec master-goggles.org.` and look out for an `ad` flag in the `HEADER` section or a `do` flag in the `OPT PSEUDOSECTION`:

```txt
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 56060
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags: do; udp: 65494

# (...snip...)
```

If the first `ad` flag is present, it means that the provider verifies the security itself; if the `do` flag is present, it means the zone info is correct.

A status of `SERVERFAIL` implies the query wasn't successful.


---


### Connect Postfix with OpenDKIM

Postfix can talk to OpenDKIM via a Unix socket file.

The default socket file used by OpenDKIM is `/var/run/opendkim/opendkim.sock`, as shown in `/etc/opendkim.conf`.

But the postfix SMTP daemon shipped with Ubuntu runs in a chroot jail, which means the SMTP daemon resolves all filenames relative to the Postfix queue directory (`/var/spool/postfix`).

So we need to change the socket file.

Edit the OpenDKIM main configuration file.

```bash
$> sudo vi /etc/opendkim.conf
```

```conf
# Find the following line:
# Socket local:/var/run/opendkim/opendkim.sock

# Replace it or add the following line if missing:
Socket local:/var/spool/postfix/opendkim/opendkim.sock
```

Create a directory to hold the OpenDKIM socket file and only allow opendkim user and postfix group to access it.

```bash
$> sudo mkdir /var/spool/postfix/opendkim
$> sudo chown opendkim:postfix /var/spool/postfix/opendkim
```

If you can find the following line in `/etc/default/opendkim` file.

```conf
SOCKET="local:/var/run/opendkim/opendkim.sock"
# or
SOCKET=local:$RUNDIR/opendkim.sock
# Change it to:
SOCKET="local:/var/spool/postfix/opendkim/opendkim.sock"
```

After that, we need to edit the Postfix main configuration file.

```bash
$> sudo vi /etc/postfix/main.cf
```

Add the following lines at the end of this file to connect Postfix with OpenDKIM:

```conf
# Milter configuration
milter_default_action = accept
milter_protocol = 6
smtpd_milters = local:opendkim/opendkim.sock
non_smtpd_milters = $smtpd_milters
```

_Milter protocol should be 6 for Postfix versions >= 2.6 (not 2 as in the past)._

Save and close the file. Restart OpenDKIM and Postfix.

```bash
$> sudo systemctl restart opendkim postfix
```

OpenDKIM won’t produce any message if it fails to restart.
Run the following command to check its status. Make sure it’s running:

```bash
$> systemctl status opendkim
```

Since Postfix after version 3+ runs by default in multi-instance mode, to see all the spawn instances use:

```bash
$> systemctl status postfix*
```

In case of Kernel or important system upgrades, remember to issue a full `sudo reboot` of the machine to allow the services to reconnect properly to the sockets at start.


---


## 4. Create a DMARC TXT DNS Record

**References:**

- [Add your DMARC record](https://support.google.com/a/answer/2466563?hl=en)

The **DMARC** protocol can enforce a policy on DKIM & SPF usage.

In your DNS management interface, create a new `TXT` record like the one below.

The following example applies the "reject" policy to any outgoing email *not* matching the domain name (in relaxed mode - that is, subdomains may be valid) for both DKIM & SPF record checks, with no DMARC email results reports (no `rua` or `ruf` options).

```txt
TXT  _dmarc(.master-goggles.org)   v=DMARC1; p=reject; adkim=r; aspf=r
```


---


## 5. Reverse DNS: PTR DNS Record

**References:**

- [Email DNS records](https://www.rackaid.com/blog/email-dns-records/).
- [How to set up reverse DNS zone and PTR records](https://help.returnpath.com/hc/en-us/articles/360019088671-How-to-set-up-reverse-DNS-zone-and-PTR-records-)
- [How to setup Reverse DNS and PTR records](https://www.computerworld.com/article/2833006/how-to-setup-reverse-dns-and-ptr-records.html)

Go to the [`dig` web interface](https://www.digwebinterface.com/). Enter the IP address to check, selecting "Reverse" with "Default" resolver.


Regarding DigitalOcean, currently their web dashboard UI does not support setting PTR records directly because they create the PTR records automatically based upon the chosen Droplet name.

So, if the Droplet name differs from the domain, just rename it as the actual domain name in order to have a new valid PTR record set up for the server IP automatically.

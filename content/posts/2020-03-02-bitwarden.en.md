---
title: Setting Up Your Own Bitwarden Password Manager Server
date: 2020-03-02 00:10:00 +0800
tags: [bitwarden, password]
slug: bitwarden
---

## Background

I started using [1Password](https://1password.com/) as my password manager around 2015. I chose it for multi-platform sync, convenient password filling, and a solid interaction design. The most important point was that I could control the password vault myself (instead of using the official cloud sync). The biggest problem was that sync only supported Dropbox, so every sync required a VPN.

However, after `1Password` started offering a subscription version in 2016–2017, it initially still kept a one-time purchase option for a perpetual license, and both versions continued to receive updates together. Then updates to the standalone version gradually slowed, and the focus shifted to the subscription version, which of course makes more money for the company. The last Windows [standalone version](https://app-updates.agilebits.com/product_history/OPW4) was released in September 2017, and the last Mac [standalone version](https://app-updates.agilebits.com/product_history/OPM4) was released in May 2018. Even though it was no longer updated, I did not have special requirements for password management, and the existing version was enough, so I kept using it. Then one day I suddenly found that the Chrome `1Password` extension no longer worked, and that was a heavy-use scenario. At that point I could only open the app and search manually. As a chronic procrastinator, I did not look for an alternative right away (actually I did look, but never followed through). It was not until I recently switched to a new phone that I decided to move to a new password manager.

I did not spend much time looking for a new option and quickly settled on Bitwarden: open source, multi-platform, feature-complete, and even possible to self-host. What reason is there not to use it? Although using official storage would not be a big problem, and I did try it at first, self-hosting gives me more control.

## Setting Up the Web Server

- You need your own server and your own domain. It is recommended to use a subdomain for the Bitwarden service. The rest of this article uses `bw.yourdomain.com` as the example. Domains in China require a complicated ICP filing process; overseas domains are much more convenient. This process will not be covered in detail here.

- Apply for an HTTPS certificate. I have to say that [acme.sh](https://github.com/acmesh-official/acme.sh) makes one-click certificate issuance and deployment extremely convenient.

  - Install acme.sh

    ```bash
    curl  https://get.acme.sh | sh
    ```

  - Generate the certificate

    Here we use standalone mode. Make sure this domain is not already in use. If the default port 80 is already in use, you can specify another port.

  ```bash
  acme.sh  --issue -d xx.yourdomain.com --standalone
  ```

  - Copy the certificate: the nginx configuration file and certificate files are placed in the `/etc/nginx/conf.d/` directory

    ```bash
    acme.sh --installcert -d xx.yourdomain.com \
    --fullchain-file /etc/nginx/conf.d/xx.yourdomain.com.crt \
    --key-file /etc/nginx/conf.d/xx.yourdomain.com.key \
    --reloadcmd "systemctl restart nginx"
    ```

- Use nginx to forward the domain. Requests to `https://xx.yourdomain.com` are forwarded to local port 12345, which is the port of the Bitwarden service deployed later. The complete nginx configuration file `/etc/nginx/conf.d/xx.yourdomain.com.conf` is as follows:

  ```bash
  server {
      listen 443 ssl;
      server_name xx.yourdomain.com;
      ssl_certificate conf.d/xx.yourdomain.com.crt;
      ssl_certificate_key conf.d/xx.yourdomain.com.key;
      ssl_session_timeout 5m;
      ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
      ssl_ciphers ECDHE-RSA-AES128-GCM-SHA256:HIGH:!aNULL:!MD5:!RC4:!DHE;
      ssl_prefer_server_ciphers on;

      location / {
          proxy_pass http://127.0.0.1:12345;
          proxy_set_header Upgrade $http_upgrade;
          proxy_set_header Connection "upgrade";
      }
  }
  ```

  Here the request is forwarded to local port 12345 (the address of the Bitwarden service we will deploy later)

## Deploying the Bitwarden Service

Because the official service requires SQL Server and uses a lot of resources, [bitwarden_rs](https://github.com/dani-garcia/bitwarden_rs) is recommended. It is a Bitwarden-compatible server implemented in Rust. This is one of the benefits of open source.

Docker installation is extremely convenient and takes only two commands. In the second command, I changed the external port to 12345 instead of the default 80, which is the nginx forwarding target configured earlier.

```bash
docker pull bitwardenrs/server:latest
docker run -d --name bitwarden -v /bw-data/:/data/ -p 12345:80 bitwardenrs/server:latest
```

## Migrating Data from 1Password

The official [guide](https://help.bitwarden.com/article/import-from-1password/) is fairly clear, and the import is quick. A few notes:

- Login information can be migrated successfully, including login password history and favorites, which import into Bitwarden fairly completely;

- Secure notes, as well as categories such as passwords, memberships, passports, software licenses, and bank accounts, can be imported into Bitwarden successfully, but they all exist as secure notes. Except for some fields, the original information is basically saved as custom fields;

  These custom fields have problems. For example, a passport expiration date is stored in 1Password as a timestamp rather than a visible date format (which is reasonable, because the display format can be changed), so after importing into Bitwarden it becomes a string of numbers. Gender is stored as male/female, and after import it remains those strings. Bitwarden custom field types only include text and bool, and no other types!

## Usage Impressions

1. 1Password has a very complete set of types, including credit cards, passports, bank accounts, email, software licenses, servers, databases, and more, and the fields for each type are very complete. By comparison, Bitwarden only has Card and Identity. Card has only the most basic credit card fields, while Identity is relatively complete personal information. So besides login passwords, Bitwarden is still not very convenient for maintaining other data.
2. 1Password syncs automatically in near real time, while Bitwarden's automatic sync interval is very long, only once every few hours, and I did not find an option to set the automatic sync interval. The official reply is [here](https://www.reddit.com/r/Bitwarden/comments/75i6xm/is_there_a_way_to_change_the_sync_frequency/). There really is no related sync interval option, so you can only sync manually;
3. Other notes to be added

## Two-Factor Authentication (TOTP)

TOTP (Time-based One-Time Password) literally means a one-time password with an expiration time. It is used here for second-factor verification at login, so we will just call it two-factor authentication. If you want to learn more about TOTP, [this article](https://www.iplaysoft.com/two-factor-authentication.html) is a good introduction, and of course you can also read the [wiki](https://en.wikipedia.org/wiki/Time-based_One-time_Password_algorithm).

The TOTP feature that requires a paid plan in the official version is supported directly when you self-host bitwarden_rs. However, because it involves scanning a QR code, the related operations need to be done in the Bitwarden app on your phone. The steps are simple: edit the corresponding login item, choose the TOTP field, scan the QR code on the screen, and you are done! In actual use, it does not automatically switch to the TOTP code, and you need to copy it manually (or maybe I am using it the wrong way? I will confirm later).

One more note: the Bitwarden master account can also enable TOTP. The question is, can you use Bitwarden as your own TOTP service? Imagine this: you need a verification code to log in to Bitwarden, and you can only get that code by entering Bitwarden. That is a deadlock, and you cannot get in. So do not do this. Use Authy or Google Authenticator instead.

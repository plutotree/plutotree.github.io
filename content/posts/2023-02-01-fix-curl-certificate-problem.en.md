---
title: Notes on a curl HTTPS Certificate Issue
date: 2023-02-01 12:30:00 +0800
tags: [ssl]
slug: fix-curl-certificate-problem
---

## Problem Description

After a recent certificate renewal, I found that using the curl command on a Linux server produced `curl: (60) Peer's Certificate issuer is not recognized.`

```bash
[root@centos]# curl "https://www.plutotree.cn"
curl: (60) Peer's Certificate issuer is not recognized.
More details here: http://curl.haxx.se/docs/sslcerts.html

curl performs SSL certificate verification by default, using a "bundle"
 of Certificate Authority (CA) public keys (CA certs). If the default
 bundle file isn't adequate, you can specify an alternate file
 using the --cacert option.
If this HTTPS server uses a certificate signed by a CA represented in
 the bundle, the certificate verification probably failed due to a
 problem with the certificate (it might be expired, or the name might
 not match the domain name in the URL).
If you'd like to turn off curl's verification of the certificate, use
 the -k (or --insecure) option.
```

Adding the `--verbose` parameter gives more detailed information

```bash
* Initializing NSS with certpath: sql:/etc/pki/nssdb
*   CAfile: /etc/pki/tls/certs/ca-bundle.crt
  CApath: none
* Server certificate:
*       subject: CN=plutotree.cn
*       start date: Feb 01 09:09:40 2023 GMT
*       expire date: May 02 09:09:39 2023 GMT
*       common name: plutotree.cn
*       issuer: CN=R3,O=Let's Encrypt,C=US
* NSS error -8179 (SEC_ERROR_UNKNOWN_ISSUER)
* Peer's Certificate issuer is not recognized.
* Closing connection 0
```

Accessing the site in a browser worked normally, whether in Chrome or Safari.

## Diagnosis and Fix

### Trying to Update Root Certificates Did Not Help

The first suspicion was a root certificate problem. After searching, the most common solution was to update the root certificates. On `centos`, run the following commands:

```bash
yum install ca-certificates
update-ca-trust force-enable
update-ca-trust extract
```

### Trying to Update the Certificate Manually

Another idea was to add the website certificate manually, but that is ultimately not a good approach. I tried it briefly (and it still did not work) and then gave up (probably because some step was wrong).

### Switching from ZeroSSL Back to Let's Encrypt

When I updated the certificate with `acme.sh` this time, there was a prompt that the default service had switched to ZeroSSL. I suspected that a certificate issued by ZeroSSL might not be recognized correctly, so I switched back to Let's Encrypt. The result, of course, was still no change.

### Finding an Important Note

In acme.sh I found an important note:

> Nginx's `ssl_certificate` configuration should use `/etc/nginx/ssl/fullchain.cer`, not `/etc/nginx/ssl/<domain>.cer`; otherwise the `SSL Labs` test will report a `Chain issues Incomplete` error.

I immediately tried copying the file manually and modifying the Nginx configuration, and the problem was solved at once.

The previous certificate installation command did not specify `--fullchain-file` at all. It only specified `--key-file` and `--cert-file`. Under Nginx, `--cert-file` is not needed, while `--fullchain-file` is required. I misread this point when I looked at the documentation earlier, and that caused the trouble.

```bash
acme.sh --install-cert -d plutotree.cn --cert-file /etc/nginx/conf.d/plutotree.cn.cer  --key-file /etc/nginx/conf.d/plutotree.cn.key --fullchain-file /etc/nginx/conf.d/fullchain.cer --reloadcmd "systemctl force-reload nginx"
```

## Lessons Learned

Search engines are not all-powerful. Read the documentation more carefully first!

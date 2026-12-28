---
title: HTTP Basic Authentication
date: 2025-04-21T21:00:00+08:00
tags: [http, Authentication]
description: For some deployed pure frontend systems, there is no built-in user verification. But we do not want other users to use them without restriction, so we want a simple user verification flow. This is where HTTP Basic Authentication comes in.
featuredImage: https://pic-1251468582.file.myqcloud.com/pic/2026/12/28/6f27c8.webp
slug: http-basic-authentication
---

<!--more-->

## What Is HTTP Basic Authentication

For some deployed pure frontend systems, there is no built-in user verification. But we do not want other users to use them without restriction, so we want a simple user verification flow. This is where HTTP Basic Authentication comes in.

HTTP Basic Authentication is a very simple authentication mechanism, widely used to protect resources of web applications. It passes the username and password through an HTTP header and applies a simple encoding with Base64 (note: this is encoding, not encryption). In practice, it needs to be used together with HTTPS to prevent plaintext credentials from being intercepted on the network.

## HTTP Basic Authentication Interaction Flow

{{< mermaid >}}
sequenceDiagram
    participant Client as Client
    participant Server as Server
    Client->>Server: Request resource (no authentication)
    Server-->>Client: Return 401 Unauthorized + WWW-Authenticate header
    Client->>Client: Prompt user for username and password
    Client->>Server: Send request (with Authorization header)
    Server->>Server: Verify username and password
    alt Verification succeeded
        Server-->>Client: Return resource (200 OK)
    else Verification failed
        Server-->>Client: Return 401 Unauthorized
    end
{{< /mermaid >}}

1. Client requests a resource: The client sends a request to the server, but does not include authentication information.
2. Server returns a 401 response: The server returns a 401 Unauthorized status code, and uses the WWW-Authenticate header to tell the client that credentials are required.
3. Client prompts for credentials: The client asks the user to enter a username and password.
4. Client sends authentication information: The client Base64-encodes the username and password and adds them to the Authorization HTTP header
5. Server verifies credentials: The server decodes and verifies that the username and password are correct.
6. Server returns a response:
   - If verification succeeds, return 200 OK and the resource.
   - If verification fails, return 401 Unauthorized and require re-authentication.

Let's look at the whole flow more clearly through curl command interaction. You can use the `-u` parameter to specify the username and password. In actual processing, `username:password` is Base64-encoded and placed in the Authorization header.

```bash
curl --verbose "https://some.examples.com"

> GET / HTTP/1.1
> Accept: */*
>
< HTTP/1.1 401 Unauthorized
< WWW-Authenticate: Basic realm="Need Authorization"

curl -u user:pwd --verbose "https://some.examples.com"
> GET / HTTP/1.1
> Authorization: Basic Base64ByUserAndPwd
> Accept: */*
>
< HTTP/1.1 200 OK
```

Let's also look at the effect of accessing this in a browser. For a site that requires verification, the browser pops up a dialog asking for a username and password:

![auth-window](https://pic-1251468582.file.myqcloud.com/pic/2025/04/21/BdTsLs.png)

## How to Configure HTTP Basic Authentication in Nginx

### Create a User Credentials File

1. Install the `htpasswd` tool:

   ```bash
   apt-get install apache2-utils
   ```

2. Create a new user; after running the command, enter the password

   ```bash
   cd /etc/nginx/conf.d/

   htpasswd -c ./auth.htpasswd username
   ```

3. Set file permissions, and set the file owner to match the nginx runtime user

   ```bash
   chmod 600 auth.htpasswd
   chown xx:xx auth.htpasswd
   ```

4. You can verify locally

   ```bash
   htpasswd -v ./auth.htpasswd username
   ```

### Configure nginx

The configuration is fairly simple; just add `auth_basic` and `auth_basic_user_file`

```conf
location / {
    auth_basic "Need Authorization";  # Authentication prompt text; display depends on the client implementation
    auth_basic_user_file /etc/nginx/conf.d/auth.htpasswd;

    # Other configuration
}
```

After configuration is complete, reload the nginx config

```bash
systemctl reload nginx
```

### Test Access

You can enter the URL in a browser to verify whether an authentication window pops up asking the user to enter a username and password. After successful verification, the server returns the resource normally; otherwise it asks for the username and password again. If the browser is closed and reopened, it will ask for the credentials again.

## How to Log In Seamlessly

Adding this step does make things more secure, but having to enter a username and password every time you open the page is quite inconvenient. We can use the browser's built-in password saving, so that the next time authentication is required, we can just click the login button.

Is it possible to go one step further, so that we do not even need to click the login button, and a trusted computer logs us in by default? [BitWarden](https://bitwarden.com/help/basic-auth-autofill/) does provide such a feature: it can autofill the username and password in a hidden way, so the user is completely unaware of it. In theory, another approach is to set the header directly through a browser extension.

## Summary

HTTP Basic Authentication is one of the simplest effective authentication methods. If you need a more complex authentication mechanism, you can consider other approaches, such as OAuth, JWT, or session-based authentication.

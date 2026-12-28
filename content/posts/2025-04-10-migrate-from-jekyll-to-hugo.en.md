---
title: "Migrating the Blog from Jekyll to Hugo: Valine Comment System Issues"
date: 2025-04-10T01:00:00+08:00
tags: [jekyll, hugo]
featuredImage: https://pic-1251468582.file.myqcloud.com/pic/2025/04/10/VZLUG8.jpg
slug: migrate-from-jekyll-to-hugo
---

I recently migrated the blog from Jekyll to Hugo. Although the Valine comment system can be configured directly in Hugo through the `hugo.toml` config file, I ran into some pitfalls in actual use. Below are the solutions I collected.

## 1. The `requiredFields` Configuration Does Not Work

The official Valine documentation says you can use the `requiredFields` config field to set required items when commenting, such as nickname and email. However, after configuring it directly in Hugo, I found that this feature does not work.

### Cause

In the Hugo theme, the file `layouts/partials/comment.html` only handles some fields and does not correctly handle `requiredFields`.

### Solution

Copy the `comment.html` file to the same directory in the project, then add the following code:

```html
{{- with $valine.requiredFields -}} {{- $commentConfig = dict "requiredFields" .
| dict "valine" | merge $commentConfig -}} {{- end -}}
```

## 2. Gravatar Avatar Display Issue

When configuring avatars, I found that random avatars could not be displayed properly, for example the following avatar URL. However, replacing the domain with [www.gravatar.com](https://www.gravatar.com/avatar/d41d8cd98f00b204e9800998ecf8427e?d=wavatar&v=1.5.2) displays correctly.  
<https://gravatar.loli.net/avatar/d41d8cd98f00b204e9800998ecf8427e?d=wavatar&v=1.5.2>

### Cause

The Gravatar proxy service gravatar.loli.net has a processing issue that prevents random avatars from displaying.

### Solution

Because the official Gravatar site has many access issues in mainland China, I switched to another Gravatar proxy: cn.gravatar.com. After adding avatar_cdn in the config file, I found that this setting does not take effect. Similar handling logic needs to be added; modify the `comment.html` file:

```html
{{- with $valine.avatar_cdn -}} {{- $commentConfig = dict "avatar_cdn" . | dict
"valine" | merge $commentConfig -}} {{- end -}}
```

After the change, Gravatar avatars and random avatars display normally again, but when the email is empty, the random avatar is not actually random.

## Avatar Does Not Randomize When Email Is Empty

### Cause

The MD5 used to fetch a random avatar is generated from the email address. When the email address is empty, the generated MD5 is fixed, so the fetched avatar is also always the same.

### Solution

Change `t.get("mail")` in `valine.min.js` to `t.get("mail") || t.get("nick")`, so that when the email is empty, the nickname is used to compute the random avatar. After the change, the file needs to be published to a CDN before it can be used; I will not go into the steps here.

## QQ Avatar and Nickname Retrieval Issue

In Valine, when a QQ number is entered in the nickname field, the expected behavior is that the QQ avatar and nickname can be retrieved, but in actual testing they could not be retrieved correctly. In Chrome's developer tools, you can see that accessing the third-party API URL returns an error:

<https://api.qjqq.cn/api/qqinfo?qq=12345>

### Cause

A few days before I wrote this article, visiting this URL directly in the browser still worked, though CORS issues would prevent it from working properly in Valine. When I visited this URL today, I found that the service is no longer available, and the page redirects to an API service platform [NaiSiMao](https://api.nsmao.net/).

### Solution

After searching on the site, I found a free [QQ information API](https://api.nsmao.net/api/qq/query). The response structure of this API is inconsistent with api.qjqq.cn used in Valine. Because the original API is offline, the correct response structure is currently unknown. Fortunately we now have powerful AI: just give the minified JS code to the AI, and it can analyze the original logic for handling QQ avatars and nicknames.

```javascript
var a = function (e, t) {
  var n = i.default.store.get(o.QQCacheKey);
  n && n.qq == e
    ? t && t(n)
    : i.default
        .ajax({
          url: "https://api.nsmao.net/api/qq/query?key=xx&qq=" + e,
          method: "get",
        })
        .then(function (e) {
          return e.json();
        })
        .then(function (n) {
          if (200 == n.code) {
            var r = n.data.nick,
              a = n.data.avatar,
              u = {
                nick: r,
                qq: e,
                pic: a,
              };
            i.default.store.set(o.QQCacheKey, u), t && t(u);
          }
        });
};
```

We have two approaches: modify on the client directly, or proxy on the server:

Option 1: Modify the request URL and response parsing logic in Valine. This is easy to change; the biggest problem is that it exposes the secret key.

- Change the request URL: `api.qjqq.cn/api/qqinfo?qq=xxx` to `https://api.nsmao.net/api/qq/query?key=xx&qq=`
- Change nickname and avatar retrieval: `{var r=n.name,a=n.imgurl` to `{var r=n.data.nick,a=n.data.avatar`.

Option 2: Provide a proxy service on the backend

Wrap a proxy API on your own server to avoid exposing the secret key. The API can be implemented with AI, but it requires extra service maintenance cost.

Below is an HTTP service implemented in Go for fetching QQ profile data. Its function is to convert the QQ profile API provided by NaiSiMao into a format compatible with Valine. You need to set the secret key and the listen port.

```golang
package main

import (
        "encoding/json"
        "fmt"
        "io/ioutil"
        "log"
        "net/http"
        "os"
)

// APIResponse represents the response from the QQ API
type APIResponse struct {
        Code     int    `json:"code"`
        Msg      string `json:"msg"`
        Data     QQData `json:"data"`
        ExecTime float64 `json:"exec_time"`
        IP       string  `json:"ip"`
}

// QQData represents the data field in the API response
type QQData struct {
        Nick      string `json:"nick"`
        Qid       string `json:"qid"`
        RegTime   string `json:"regTime"`
        Level     int    `json:"level"`
        Avatar    string `json:"avatar"`
        Email     string `json:"email"`
        IsVip     bool   `json:"is_vip"`
        IsYearsVip bool  `json:"is_years_vip"`
        VipLevel  int    `json:"vip_level"`
}

// ClientResponse represents the response we'll send to the client
type ClientResponse struct {
        Code   int    `json:"code"`
        Name   string `json:"name"`
        ImgURL string `json:"imgurl"`
        Email  string `json:"email"`
}

func main() {
        // Get the API key from environment variable or use default
        apiKey := os.Getenv("QQ_API_KEY")
        if apiKey == "" {
                apiKey = "MY_KEY" // Default key for development
        }

        http.HandleFunc("/qq_api/qqinfo", func(w http.ResponseWriter, r *http.Request) {
                // Get QQ number from query parameter
                qqNumber := r.URL.Query().Get("qq")
                if qqNumber == "" {
                        http.Error(w, "Missing qq parameter", http.StatusBadRequest)
                        return
                }

                // Construct the API URL
                apiURL := fmt.Sprintf("https://api.nsmao.net/api/qq/query?key=%s&qq=%s", apiKey, qqNumber)

                // Make the request to the QQ API
                resp, err := http.Get(apiURL)
                if err != nil {
                        log.Printf("Error making request to QQ API: %v", err)
                        http.Error(w, "Failed to fetch QQ information", http.StatusInternalServerError)
                        return
                }
                defer resp.Body.Close()

                // Read the response body
                body, err := ioutil.ReadAll(resp.Body)
                if err != nil {
                        log.Printf("Error reading response body: %v", err)
                        http.Error(w, "Failed to read QQ information", http.StatusInternalServerError)
                        return
                }

                // Parse the API response
                var apiResp APIResponse
                if err := json.Unmarshal(body, &apiResp); err != nil {
                        log.Printf("Error parsing API response: %v", err)
                        http.Error(w, "Failed to parse QQ information", http.StatusInternalServerError)
                        return
                }

                // Prepare the client response
                clientResp := ClientResponse{
                        Code:   200,
                        Name:   "",
                        ImgURL: "",
                        Email:  "",
                }

                // Only populate the fields if the API request was successful
                if apiResp.Code == 200 {
                        clientResp.Name = apiResp.Data.Nick
                        clientResp.ImgURL = apiResp.Data.Avatar
                        clientResp.Email = apiResp.Data.Email
                } else {
                        // If the API request failed, pass along the error code
                        clientResp.Code = apiResp.Code
                        log.Printf("API returned error: %s", apiResp.Msg)
                }

                // Set content type header
                w.Header().Set("Content-Type", "application/json")

                // Encode and send the response
                if err := json.NewEncoder(w).Encode(clientResp); err != nil {
                        log.Printf("Error encoding client response: %v", err)
                        http.Error(w, "Failed to encode response", http.StatusInternalServerError)
                        return
                }
        })

        // Start the HTTP server
        port := os.Getenv("PORT")
        if port == "" {
                port = "52101" // Default port
        }

        log.Printf("Starting server on port %s", port)
        if err := http.ListenAndServe(":"+port, nil); err != nil {
                log.Fatalf("Failed to start server: %v", err)
        }
}
```

You also need to configure proxy_pass forwarding in the nginx config; I will not go into that here.

## Comment Data Migration

If the URL has not changed, comment data does not need to be processed. If the URL has changed and you want to keep previous comment data, you need to migrate it manually. All Valine data is stored in LeanCloud and can be easily modified with a script.

However, because my comment volume is pitifully small, I just modified it manually.

## Summary

The Valine comment system is now essentially unmaintained, and the newer version is not fully open source either, which has significant limitations. If there is time in the future, upgrading to Waline seems like a good choice. Waline not only has more complete features, but also provides a better access experience in mainland China and open-source support. The biggest difference is actually that Waline requires a backend service, which can be seen as either an advantage or a limitation.

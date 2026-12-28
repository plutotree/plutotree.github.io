---
title: Practical Examples of MCP Applications
date: 2025-04-18T12:00:00+08:00
tags: [mcp, ai]
categories: [ai]
featuredImage: https://pic-1251468582.file.myqcloud.com/pic/2025/04/18/29ueFR.jpg
slug: practical-examples-of-mcp-applications
---

Large models are powerful, but they are not omnipotent. Since OpenAI introduced tool calling, the capability boundary of large models has been greatly expanded, but this is not a general solution. The emergence of MCP shows us a possibility of unifying and extending large model capabilities. Especially after OpenAI announced full support for MCP, this technology has gained widespread market recognition. This article aims to help you better understand what MCP can do by sharing a series of real-world cases.

<!--more-->

## Getting Recent Weather for Tourist Cities

### An Inefficient Traditional Approach

The traditional approach is not only time-consuming (usually taking more than 1 hour), but also has a high risk of human error:

1. Collect the city list: Manually compile a list of tourist cities nationwide through Baidu search
2. Collect weather data: Visit weather websites one by one and copy-paste meteorological data for each city
3. Organize the results: Manually organize scattered data into a structured table or PPT

Although developers can optimize step 2 by writing crawlers or calling APIs, for one-off needs, the time cost of developing and debugging code often outweighs the benefit.

### An Initial Attempt with AI Tools

When using large AI models such as Kimi, Doubao, and Yuanbao, it seems feasible to ask directly: [Compile the recent weather of major tourist cities nationwide and return it in table form](https://yuanbao.tencent.com/bot/app/share/chat/ntQkP3iMLbBN). However, without real-time weather data, the result is meaningless.

### The MCP Standardized Solution

If a large model can help us call APIs, the problem becomes easy to solve. However, API interfaces come in many forms; how can we unify API interface standards? MCP (Model Context Protocol) perfectly resolves the contradiction between API diversity and task complexity by unifying interface standards.

Below, let's see how the large model's answer changes after integrating an MCP with weather query functionality:

Question:
Compile the recent weather of major tourist cities nationwide and return it in table form, with one city per row

Response (data has been simplified):

| City      | Date       | Daytime Weather | Nighttime Weather | Daytime Temp | Nighttime Temp | Daytime Wind Direction | Nighttime Wind Direction | Daytime Wind | Nighttime Wind |
| --------- | ---------- | --------------- | ----------------- | ------------ | -------------- | ---------------------- | ------------------------ | ------------ | -------------- |
| Beijing   | 2025-04-18 | Moderate rain   | Light rain        | 19℃          | 8℃             | South                  | South                    | Force 1-3    | Force 1-3      |
| Beijing   | 2025-04-19 | Cloudy          | Sunny             | 21℃          | 11℃            | South                  | South                    | Force 1-3    | Force 1-3      |
| Shanghai  | 2025-04-18 | Overcast        | Overcast          | 31℃          | 18℃            | Southeast              | Southeast                | Force 1-3    | Force 1-3      |
| Shanghai  | 2025-04-19 | Light rain      | Light rain        | 28℃          | 17℃            | South                  | South                    | Force 1-3    | Force 1-3      |
| Guangzhou | 2025-04-18 | Showers         | Showers           | 28℃          | 22℃            | South                  | South                    | Force 1-3    | Force 1-3      |
| Guangzhou | 2025-04-19 | Showers         | Cloudy            | 28℃          | 23℃            | South                  | South                    | Force 1-3    | Force 1-3      |
| Shenzhen  | 2025-04-18 | Overcast        | Overcast          | 30℃          | 24℃            | Southeast              | Southeast                | Force 1-3    | Force 1-3      |
| Shenzhen  | 2025-04-19 | Overcast        | Overcast          | 30℃          | 24℃            | Southwest              | Southwest                | Force 4      | Force 4        |

Looking at the execution process, we can see that the large model automatically initiated multiple tool calls to query weather information.

![Weather MCP call](https://pic-1251468582.file.myqcloud.com/pic/2025/04/18/SSXGRw.png)

Through Cherry-Studio, you can intuitively view the full capabilities of the Amap MCP service. Weather query is only one of many standardized APIs; more importantly, it provides route planning and navigation capabilities.

![amap_tools_list](https://pic-1251468582.file.myqcloud.com/pic/2025/04/22/1FeKns.png)

## MCP Transformation Practice of an API Aggregation Platform

After the previous examples, with MCP we can automatically call various APIs, and its capabilities naturally depend on the APIs themselves. At this point, some existing API aggregation platforms can really shine. Below, using [ALApi](https://www.alapi.cn/) as an example, let's walk through the overall flow.

Common MCP services are mainly implemented with Node.js and Python, but in fact there is no language restriction; we just need to follow certain standards. This [MCP service](https://github.com/ALAPI-SDK/mcp-alapi-cn) for ALApi is implemented in Go.

1. Account and permission application

   Register an [ALApi](https://www.alapi.cn/) account, apply for a [token](https://www.alapi.cn/dashboard/data/token), and apply for the required [APIs](https://www.alapi.cn/explore).

   ![alapi-api](https://pic-1251468582.file.myqcloud.com/pic/2025/04/22/AYOLAT.png)

2. Service deployment

   Compile the MCP service. After a successful compile, `mcp-alapi-cn.exe` will be generated

   ```bash
   git clone "https://github.com/ALAPI-SDK/mcp-alapi-cn.git"
   cd mcp-alapi-cn
   go build
   ```

3. System integration

   Configure the MCP service in Cherry-Studio. The name can be anything; for the command, fill in the full path of the previously compiled `mcp-alapi-cn.exe`, and configure the applied token as an environment variable.

   ![alapi-setting](https://pic-1251468582.file.myqcloud.com/pic/2025/04/22/OUwAgO.png)

   If configuring in other clients such as Cline or Claude, you can paste the following JSON (you need to merge it with other MCP configs)

   ```json
   {
     "mcpServers": {
       "ALAPI": {
         "name": "ALAPI",
         "type": "stdio",
         "isActive": true,
         "command": "D:\\xxx\\mcp-alapi-cn.exe",
         "args": [],
         "env": {
           "ALAPI_TOKEN": "YOUR_API_TOKEN"
         }
       }
     }
   }
   ```

4. Enable MCP

   After configuration is complete, when accessing the large model in Cherry-Studio, just check the corresponding MCP service

   ![cherry-studio-select-mcp](https://pic-1251468582.file.myqcloud.com/pic/2025/04/22/Hty52M.png)

### Application Scenarios

1. Query oil prices: executed one tool (api/oil) query

   ![search-oil-price](https://pic-1251468582.file.myqcloud.com/pic/2025/04/22/ODEKpp.png)

2. Query exchange rates: executed four tool (api/exchange) queries

   ![search-exchange](https://pic-1251468582.file.myqcloud.com/pic/2025/04/22/xHyKMW.png)

3. Query prices of gold and other precious metals:

   ![search-gold-price](https://pic-1251468582.file.myqcloud.com/pic/2025/04/22/ofiZ00.png)

In this way, all API endpoints on ALApi can be converted into MCP services for large models to use.

![alapi-api-list](https://pic-1251468582.file.myqcloud.com/pic/2026/12/28/c53cd9.webp)

### Behind the Scenes

How is the entire flow implemented? Looking at the code, we can see that it first fetches the list of all APIs the user has permission to access (name, description, parameter list, etc.) through the `/api/user_apis` endpoint, then registers these APIs one by one. The core tool registration code is as follows:

```golang
func (s *Server) registerOpenAPITools(doc *openapi3.T) error {
    toolCount := 0
    for path, item := range doc.Paths.Map() {
        if item.Post != nil {
            tool := mcp.NewTool(path, mcp.WithDescription(item.Post.Summary))
            schema := item.Post.RequestBody.Value.Content["application/json"].Schema

            requiredParams := make(map[string]bool)
            for _, required := range schema.Value.Required {
                requiredParams[required] = true
            }

            for paramName, ref := range schema.Value.Properties {
                description := ref.Value.Description
                if requiredParams[paramName] {
                    mcp.WithString(paramName, mcp.Description(description), mcp.Required())(&tool)
                } else {
                    mcp.WithString(paramName, mcp.Description(description))(&tool)
                }
            }

            s.mcpServer.AddTool(tool, s.wrapHandler(s.handler.Handle))
            toolCount++
        }
    }

    if toolCount == 0 {
        return fmt.Errorf("no tools were registered from the OpenAPI spec")
    }

    return nil
}
```

## Summary

The greatest role of MCP is that it implements standardized API interfaces and establishes a unified interaction standard. More importantly, this specification has gained widespread market recognition.

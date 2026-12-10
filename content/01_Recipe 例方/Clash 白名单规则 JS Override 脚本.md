---
dg-publish: true
---

```
const main = (config) => {
    // 如果 config 是空的，直接返回
    if (!config) return config;

    // ==================== 1. 添加 rule-providers (Loyalsoldier) ====================
    if (!config['rule-providers']) {
        config['rule-providers'] = {};
    }

    const providers = {
        reject: {
            type: "http",
            behavior: "domain",
            url: "https://cdn.jsdelivr.net/gh/Loyalsoldier/clash-rules@release/reject.txt",
            path: "./ruleset/reject.yaml",
            interval: 86400
        },
        direct: {
            type: "http",
            behavior: "domain",
            url: "https://cdn.jsdelivr.net/gh/Loyalsoldier/clash-rules@release/direct.txt",
            path: "./ruleset/direct.yaml",
            interval: 86400
        },
        proxy: {
            type: "http",
            behavior: "domain",
            url: "https://cdn.jsdelivr.net/gh/Loyalsoldier/clash-rules@release/proxy.txt",
            path: "./ruleset/proxy.yaml",
            interval: 86400
        },
        apple: {
            type: "http",
            behavior: "domain",
            url: "https://cdn.jsdelivr.net/gh/Loyalsoldier/clash-rules@release/apple.txt",
            path: "./ruleset/apple.yaml",
            interval: 86400
        },
        icloud: {
            type: "http",
            behavior: "domain",
            url: "https://cdn.jsdelivr.net/gh/Loyalsoldier/clash-rules@release/icloud.txt",
            path: "./ruleset/icloud.yaml",
            interval: 86400
        }
    };

    // 合并 rule-providers（已有则保留）
    config['rule-providers'] = { ...providers, ...config['rule-providers'] };

    // ==================== 2. 处理 rules（白名单模式）===================
    if (!config.rules) {
        config.rules = [];
    }

    const newRules = [];

    // 【A. 自定义强制直连域名区】（手动补漏放在这里，优先级最高）
    // --------------------------------------------------------
    // 示例 1：让整个 example.cn 及其子域名全部强制直连
    // newRules.push("DOMAIN-SUFFIX,example.cn,DIRECT");
    
    // 示例 2：精确让某个特定域名直连
    // newRules.push("DOMAIN,test.com,DIRECT");
    
    // 如果你有新的国内网站漏网，直接在下方复制一行修改即可：
    // newRules.push("DOMAIN-SUFFIX,这里换成新域名,DIRECT");


    // --------------------------------------------------------
    // 【B. 标准分流规则区】
    // --------------------------------------------------------

    // 广告拦截
    newRules.push("RULE-SET,reject,REJECT");

    // Apple / iCloud 优化
    newRules.push("RULE-SET,apple,DIRECT");
    newRules.push("RULE-SET,icloud,DIRECT");

    // 国内直连
    newRules.push("RULE-SET,direct,DIRECT");

    // 国外走代理（把 PROXY 改成你机场的节点选择组名称！）
    newRules.push("RULE-SET,proxy,YKKCLOUD");   // ←←← 这里改成你的组名

    // 保留机场原有的规则（放在社区规则之后）
    config.rules.forEach(rule => {
        if (!newRules.includes(rule)) {
            newRules.push(rule);
        }
    });

    // 最后兜底（白名单核心）
    newRules.push("MATCH,YKKCLOUD");   // ←←← 同样改成你的组名

    config.rules = newRules;

    return config;
};
```



### 如何手动在 direct 自定义列表里加域名

>既然你追求的是“本地绝不发起国外域名明文查询”的硬约束，那么在白名单模式里，域名规则集（RULE-SET）就是唯一的判别标准。漏网的国内网站，应该通过“手动在 direct 自定义列表里加域名”来解决，而不是为了偷懒，用 GEOIP,CN 去大规模探测。

>如何手动在 direct 自定义列表里加域名”

---

找到你刚才录入的 JS Override 脚本，定位到 **`// ==================== 2. 处理 rules（白名单模式）===================`** 下方的 `const newRules = [];` 区域。

我们在这个区域，利用 Clash 的 `DOMAIN`（完全匹配）或 `DOMAIN-SUFFIX`（后缀匹配）语法，把你想直连的域名手工写进去。

- **`DOMAIN,域名,DIRECT`**：精确匹配某一个域名。例如 `DOMAIN,download.alicdn.com,DIRECT`。
- **`DOMAIN-SUFFIX,域名,DIRECT`**：匹配该域名及其所有的二级、三级子域名（**最常用**）。例如 `DOMAIN-SUFFIX,baidu.com,DIRECT`。

### 为了确保脚本能被系统正确加载并产生效果，不要忘了：

1. 回到 FlClash 的 **订阅列表** 界面。    
2. 找到你当前正在使用的机场订阅，点击旁边的 **“刷新/更新” (Update)** 按钮。    
	- **关键原理**：此时 FlClash 会从机场下载原厂配置，在下载完成的一瞬间，它会自动运行你刚刚录入的 JS 脚本。脚本会将原厂的 `GEOIP,CN` 剔除，并将 Loyalsoldier 社区规则集以正确的顺序插入进去，生成最终的完美白名单配置文件。








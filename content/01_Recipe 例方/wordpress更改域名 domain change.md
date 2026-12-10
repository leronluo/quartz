---
dg-publish: true
---
**11, 更改ngnix中vhost文件.** 我自己主机的地址在: /usr/local/nginx/conf/vhost

其中, 遇到问题是, 关于ssl的, 我曾有两个配置文件, 监听了ssl入站的call, 导致浏览器https输入, 自动连接到了这两个配置文件, 而跳过了应有的. 解决: 删了相关的ssl文件. 关于ssl, 由于我用cloudflare代理, 它可以自动配置ssl, 由于我的主机上没有做ssl, 所以在cloudflare中要选择flexible, 这样就可以’假装’ssl(实际从cloudflare<>主机ip, 还是http), 但提高了浏览体验, 解决了浏览器输入https不能访问或者报警等问题.

**22, 对于wordpress, 要更改数据库中的相关内容,** 因为它用的是”绝对地址”

首先, 要装phpmyadmin面板, 如果已经装好, 在//ip/phpmyadmin地址可以访问. 每一个wwwroot下的wordpress, 都是用的分立的数据库title, 我的是: leronluo—wp_ | mo.leronluo—mowp_

对于每一个分别改:

在右侧的表中找到 `wp_options`（`wp_` 是默认前缀，如果你的前缀不同，请找到对应的表）。

在列表中，找到 `option_name` 字段为 `siteurl` 和 `home` 的这两行。

点击这两行旁边的“编辑”（Edit）按钮。将 `option_value` 字段中的旧域名（例如 `http://olddomain.com`）修改为你的新域名（例如 `http://newdomain.com`）。

---

在 phpMyAdmin 中，点击你的数据库名称，然后选择顶部的 **“SQL”** 选项卡。

在 SQL 查询框中，输入以下 SQL 语句。**务必将 `wp_posts` 和域名替换成你的实际值**。

```sql
UPDATE wp_posts SET post_content = REPLACE(post_content, '<http://olddomain.com>', '<http://newdomain.com>');

```

这条语句的作用是，在 `wp_posts` 表的所有 `post_content` 字段中，将旧域名替换为新域名。 点击“执行”（Go）按钮运行这条语句。

遇到过的问题: 有文章建议用wordpress插件改, 实际操作时走不下去. 用不了.
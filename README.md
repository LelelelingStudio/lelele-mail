# lelele-mail

了了了岭工作室的官方邮箱入口页，线上地址 **https://mail.leleleling.site**

## 这是什么

一个静态入口页，不是邮箱本体。真正的收发在 Lark 里完成，这个页面负责品牌展示、邮箱地址公示（点击可复制）和跳转入口。

## 为什么不做成真邮箱

网页邮箱需要邮件服务器、反垃圾、IP 信誉等基础设施，由 Lark 托管提供。页面上不放密码输入框——假的登录框要么连不上，要么会泄露凭据。

## 文件

- `index.html` — 页面，样式全部内联，无外部依赖
- `CNAME` — GitHub Pages 自定义域名声明，别删

## 部署

推到 main 分支自动发布，无需其他操作。

```bash
git add -A && git commit -m "..." && git push
```

## DNS

不需要单独记录。`*.leleleling.site` 泛解析已指向 `lelelelingstudio.github.io`，GitHub Pages 按 Host 头路由到本仓库。

**注意**：不要给 `mail` 单独加 CNAME 记录。一旦加了，它会覆盖泛解析，反而要额外维护。

## 改内容

编辑 `index.html` 后推上去即可。两个邮箱地址在 `data-mail` 属性和 `.addr-mail` 文本里，改的时候两处都要改。

## 后续可能

在线表单投稿、邮箱使用规范说明、公众开放注册（需要自建邮件服务，当前不做）。

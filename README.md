# lelele-mail

了了了岭工作室的官方邮箱入口页，线上地址 **https://mail.leleleling.site**

## 这是什么

一个静态入口页，不是邮箱本体。真正的收发在 Lark 里完成，这个页面负责品牌展示、邮箱地址公示（点击可复制）和跳转入口。

## 为什么不做成真邮箱

网页邮箱需要邮件服务器、反垃圾、IP 信誉等基础设施，由 Lark 托管提供。页面上不放密码输入框——假的登录框要么连不上，要么会泄露凭据。

## 文件

- `index.html` — 唯一的页面文件，样式全部内联，无外部依赖

## 部署

```bash
cd ~/Documents/GitHub/lelele-mail
surge . mail.leleleling.site
```

Surge 会自动为自定义域名签发 Let's Encrypt 证书。国内访问可能需要代理。

## DNS

| 类型 | 名称 | 值 |
|---|---|---|
| CNAME | mail | na-west1.surge.sh |

只用 DNS，不开代理。

## 改内容

直接编辑 `index.html`，重新执行部署命令即可。两个邮箱地址在 HTML 里的 `data-mail` 属性和 `.addr-mail` 文本中，改的时候两处都要改。

## 后续可能

在线表单投稿、邮箱使用规范说明、公众开放注册（需要自建邮件服务，当前不做）。
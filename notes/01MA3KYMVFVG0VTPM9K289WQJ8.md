---
title: "Terraform data source 在 plan 阶段读取，带时效的 kubeconfig 要从 plan 开始算"
display: true
tags:
  - kubernetes
  - terraform
date: 2026-12-18
---

Terraform 的 data source 在 `plan` 阶段就会读取，准确说是 plan 开头的 refresh，在计算 diff 之前。只要参数在 plan 时已知，每次 plan 都会重新读，state 里的旧值不会被复用（`-refresh=false` 也跳不过 data source）。provider 配置也在 plan 阶段求值，所以靠 data source 喂给 provider 的凭据同样受这个时机影响。

如果参数引用了 plan 时还未知的值，或依赖的资源本轮有变更，读取才会推迟到 apply，plan 输出里显示 `(known after apply)`。

所以带时效的 kubeconfig 要按这条时间线算：

- `terraform plan -out=tfplan` 时 data source 已经读过一次，短期 token 从这时开始进入倒计时，审批排队和 apply 的时间都要算进去。`terraform apply tfplan` 不会重新读，会原样使用 plan 里的值。
- 不带 plan 文件的 `terraform apply` 会重新 plan，也会重新读 data source。
- TTL 的起点是凭证签发时，不是 plan 时。如果读的是已有的 kubeconfig 文件，剩余有效期可能已经比 TTL 短。

要避免 plan 和 apply 之间凭据过期，优先让 kubeconfig 用 exec 凭证插件（如 `aws eks get-token`）按需换 token，而不是在 data source 里固定一份快照。如果要用 Terraform 的时间函数算有效期：`plantimestamp()` 是 plan 时的时间，`timestamp()` 要到 apply 才取值。

参考：
- [Data sources](https://developer.hashicorp.com/terraform/language/data-sources)
- [plantimestamp](https://developer.hashicorp.com/terraform/language/functions/plantimestamp)
- [timestamp](https://developer.hashicorp.com/terraform/language/functions/timestamp)
- [Why does -refresh=false not disable refresh of data sources?](https://discuss.hashicorp.com/t/why-does-refresh-false-not-disable-refresh-of-data-sources/46264)


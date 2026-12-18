---
title: "Terraform data source 在 plan 阶段读取"
display: true
tags:
  - kubernetes
  - terraform
date: 2026-12-18
---

Terraform 的 data source 默认在 `terraform plan` 阶段读取（plan 开头的 refresh，在计算 diff 之前）。每次 plan 都会重新读，不复用 state 里的旧值。

只有当参数引用了 plan 时还未知的值，或依赖的资源本轮有变更时，读取才推迟到 apply，plan 里显示 `(known after apply)`。

用 `terraform plan -out=tfplan` 保存 plan 时，读取结果也会存进 plan 文件；`terraform apply tfplan` 不会重新读。不带 plan 文件的 `terraform apply` 会重新 plan，也就重新读。

所以带时效的 kubeconfig，要从 data source 被读取（plan）时开始算有效期；保存 plan 等审批的话，等待时间也在消耗它。

参考：https://developer.hashicorp.com/terraform/language/data-sources

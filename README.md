
# 谷歌防红检测系统（Google Safe Browsing Demo）

一个用于演示 **浏览器危险网站检测 / 域名安全监测** 的示例项目。

当网站被浏览器或安全系统识别为风险站点时，用户可能会看到：

- Dangerous site
- Deceptive site ahead
- Malware warning
- 此网站可能包含恶意内容

很多站长把这种情况称为：

**网站变红 / 域名被标记 / 浏览器危险网站**

本项目用于研究 **网站安全检测机制与域名安全状态监控**。

---

# 项目功能

示例项目包含：

- 域名安全检测示例
- 浏览器安全状态判断
- 基础网站安全监测逻辑

---

# 可能触发浏览器警告的原因

例如：

- 恶意脚本
- 欺诈页面
- 钓鱼网站
- 恶意下载
- 域名历史风险

---

# 示例检测代码

```php
<?php

$domain = $_SERVER['HTTP_HOST'];

echo "Checking domain safety: " . $domain;

?>
```

---

# 关键词

谷歌防红  
浏览器危险网站  
Chrome危险网站  
域名变红  
域名被标记  
Google Safe Browsing  

---

# 无相盾广告安全系统

更多安全方案：

https://wuxiangdun.com/

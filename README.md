# IPTV 台标库

按播放列表的 `tvg-id` 命名。默认目录 `logos/` 覆盖 140 个频道中的 121 个。24 个使用官网原图，97 个使用 [taksssss/tv](https://github.com/taksssss/tv/tree/425aaea69f8227f2018a87ae4ec6112605085e30/icon) 的图片。另有 3 个兼容文件名，不重复计数。

## 官网来源

- [央视网](https://tv.cctv.com/cctv1/) 提供 CCTV-1 至 CCTV-17 和 CCTV-5+。CCTV-4 使用亚洲版。
- [中国淮安网](https://www.zghaw.cn/live) 的综合、公共和影视娱乐频道分别对应 live_logo1、live_logo2、live_logo3。
- [齐鲁网](https://v.iqilu.com/live/sdtv/) 的山东卫视分享图标。
- [CGTN](https://www.cgtn.com/tv) 的方形标志和 [CGTN 俄语](https://russian.cgtn.com/) 的俄语标志。

## 官网小图

[江苏广电](https://live.jstv.com/) 的[原始图集](official-small/江苏广电.png)每格为 28 × 28 像素。按[直播页程序](https://live.jstv.com/assets/js/311.ea166a1e.js)的横向偏移提取，保留原始像素。江苏新闻对应官网的江苏公共新闻。[湖北卫视](https://news.hbtv.com.cn/app/tv/) 提供 50 × 50 的 JPEG。小图放在 [official-small](official-small/sources.csv)，默认播放列表仍可使用较大的第三方图片。

<img src="official-small/%E6%B1%9F%E8%8B%8F%E5%8D%AB%E8%A7%86.png" alt="江苏卫视" title="江苏卫视"/> 江苏卫视　<img src="official-small/%E6%B1%9F%E8%8B%8F%E5%9F%8E%E5%B8%82.png" alt="江苏城市" title="江苏城市"/> 江苏城市　<img src="official-small/%E6%B1%9F%E8%8B%8F%E6%96%B0%E9%97%BB.png" alt="江苏新闻" title="江苏新闻"/> 江苏新闻　<img src="official-small/%E6%B1%9F%E8%8B%8F%E7%BB%BC%E8%89%BA.png" alt="江苏综艺" title="江苏综艺"/> 江苏综艺　<img src="official-small/%E6%B1%9F%E8%8B%8F%E5%BD%B1%E8%A7%86.png" alt="江苏影视" title="江苏影视"/> 江苏影视　<img src="official-small/%E6%B1%9F%E8%8B%8F%E4%BD%93%E8%82%B2%E4%BC%91%E9%97%B2.png" alt="江苏体育休闲" title="江苏体育休闲"/> 江苏体育休闲　<img src="official-small/%E6%B1%9F%E8%8B%8F%E6%95%99%E8%82%B2.png" alt="江苏教育" title="江苏教育"/> 江苏教育　<img src="official-small/%E6%B1%9F%E8%8B%8F%E5%9B%BD%E9%99%85.png" alt="江苏国际" title="江苏国际"/> 江苏国际　<img src="official-small/%E4%BC%98%E6%BC%AB%E5%8D%A1%E9%80%9A.png" alt="优漫卡通" title="优漫卡通"/> 优漫卡通　<img src="official-small/%E6%B9%96%E5%8C%97%E5%8D%AB%E8%A7%86.jpg" alt="湖北卫视" title="湖北卫视"/> 湖北卫视

[来源清单](channels.csv) 记录频道、相对路径、像素尺寸、原图地址和 SHA-256。新增图片后请同步更新清单。台标权利归各自权利人，公开分发前请核实授权。

## 接入

将 `logos/` 作为静态目录提供给播放器，令播放列表中的 `$logo` 指向该目录的 HTTP(S) 地址，末尾不加斜杠。为兼容原播放列表，另存了三个同内容的文件，更新时需同步。

| 频道文件 | 兼容文件 |
| --- | --- |
| CCTV-4K.png | CCTV4K.png |
| 梨园频道.png | 梨园.png |
| 书画频道.png | 书画.png |

## 待补齐

南京文旅记录、高淳新闻、徐州一套、徐州二套、徐州三套、新沂一套、苏州五套、南通一套、南通二套、南通三套、泗洪综合、东海综合、常州综合、镇江教育民生、环球购物、精彩竞技、精彩篮球、精彩青少、精彩广场舞

[南京广电](https://www.nbs.cn/live/?id=110093)称“文旅纪录频道”，清单保留原 ID“南京文旅记录”。[苏州台直播页](https://www.csztv.com/zhibo1.shtml)只列出四路。[中广创思](https://www.cbct.cn/index.html?type=1)使用“睛彩”品牌，清单中的“精彩”系列仍待逐路核对。

## 台标预览

| 频道 | 频道 | 频道 | 频道 |
| --- | --- | --- | --- |
| <img src="logos/CCTV1.png" width="90" alt="CCTV1"><br>CCTV1 | <img src="logos/CCTV2.png" width="90" alt="CCTV2"><br>CCTV2 | <img src="logos/CCTV3.png" width="90" alt="CCTV3"><br>CCTV3 | <img src="logos/CCTV4.png" width="90" alt="CCTV4"><br>CCTV4 |
| <img src="logos/CCTV5.png" width="90" alt="CCTV5"><br>CCTV5 | <img src="logos/CCTV5%2B.png" width="90" alt="CCTV5+"><br>CCTV5+ | <img src="logos/CCTV6.png" width="90" alt="CCTV6"><br>CCTV6 | <img src="logos/CCTV7.png" width="90" alt="CCTV7"><br>CCTV7 |
| <img src="logos/CCTV8.png" width="90" alt="CCTV8"><br>CCTV8 | <img src="logos/CCTV9.png" width="90" alt="CCTV9"><br>CCTV9 | <img src="logos/CCTV10.png" width="90" alt="CCTV10"><br>CCTV10 | <img src="logos/CCTV11.png" width="90" alt="CCTV11"><br>CCTV11 |
| <img src="logos/CCTV12.png" width="90" alt="CCTV12"><br>CCTV12 | <img src="logos/CCTV13.png" width="90" alt="CCTV13"><br>CCTV13 | <img src="logos/CCTV14.png" width="90" alt="CCTV14"><br>CCTV14 | <img src="logos/CCTV15.png" width="90" alt="CCTV15"><br>CCTV15 |
| <img src="logos/CCTV16.png" width="90" alt="CCTV16"><br>CCTV16 | <img src="logos/CCTV17.png" width="90" alt="CCTV17"><br>CCTV17 | <img src="logos/%E6%B1%9F%E8%8B%8F%E5%8D%AB%E8%A7%86.png" width="90" alt="江苏卫视"><br>江苏卫视 | <img src="logos/%E6%B5%99%E6%B1%9F%E5%8D%AB%E8%A7%86.png" width="90" alt="浙江卫视"><br>浙江卫视 |
| <img src="logos/%E4%B8%9C%E6%96%B9%E5%8D%AB%E8%A7%86.png" width="90" alt="东方卫视"><br>东方卫视 | <img src="logos/%E5%AE%89%E5%BE%BD%E5%8D%AB%E8%A7%86.png" width="90" alt="安徽卫视"><br>安徽卫视 | <img src="logos/%E6%B9%96%E5%8D%97%E5%8D%AB%E8%A7%86.png" width="90" alt="湖南卫视"><br>湖南卫视 | <img src="logos/%E5%8C%97%E4%BA%AC%E5%8D%AB%E8%A7%86.png" width="90" alt="北京卫视"><br>北京卫视 |
| <img src="logos/%E6%B7%B1%E5%9C%B3%E5%8D%AB%E8%A7%86.png" width="90" alt="深圳卫视"><br>深圳卫视 | <img src="logos/%E5%B9%BF%E4%B8%9C%E5%8D%AB%E8%A7%86.png" width="90" alt="广东卫视"><br>广东卫视 | <img src="logos/%E6%B2%B3%E5%8D%97%E5%8D%AB%E8%A7%86.png" width="90" alt="河南卫视"><br>河南卫视 | <img src="logos/%E9%BB%91%E9%BE%99%E6%B1%9F%E5%8D%AB%E8%A7%86.png" width="90" alt="黑龙江卫视"><br>黑龙江卫视 |
| <img src="logos/%E5%B1%B1%E4%B8%9C%E5%8D%AB%E8%A7%86.png" width="90" alt="山东卫视"><br>山东卫视 | <img src="logos/%E5%A4%A9%E6%B4%A5%E5%8D%AB%E8%A7%86.png" width="90" alt="天津卫视"><br>天津卫视 | <img src="logos/%E5%9B%9B%E5%B7%9D%E5%8D%AB%E8%A7%86.png" width="90" alt="四川卫视"><br>四川卫视 | <img src="logos/%E9%87%8D%E5%BA%86%E5%8D%AB%E8%A7%86.png" width="90" alt="重庆卫视"><br>重庆卫视 |
| <img src="logos/%E6%B9%96%E5%8C%97%E5%8D%AB%E8%A7%86.png" width="90" alt="湖北卫视"><br>湖北卫视 | <img src="logos/%E6%B1%9F%E8%A5%BF%E5%8D%AB%E8%A7%86.png" width="90" alt="江西卫视"><br>江西卫视 | <img src="logos/%E8%B4%B5%E5%B7%9E%E5%8D%AB%E8%A7%86.png" width="90" alt="贵州卫视"><br>贵州卫视 | <img src="logos/%E4%B8%9C%E5%8D%97%E5%8D%AB%E8%A7%86.png" width="90" alt="东南卫视"><br>东南卫视 |
| <img src="logos/%E4%BA%91%E5%8D%97%E5%8D%AB%E8%A7%86.png" width="90" alt="云南卫视"><br>云南卫视 | <img src="logos/%E6%B2%B3%E5%8C%97%E5%8D%AB%E8%A7%86.png" width="90" alt="河北卫视"><br>河北卫视 | <img src="logos/%E5%B9%BF%E8%A5%BF%E5%8D%AB%E8%A7%86.png" width="90" alt="广西卫视"><br>广西卫视 | <img src="logos/%E6%B5%B7%E5%8D%97%E5%8D%AB%E8%A7%86.png" width="90" alt="海南卫视"><br>海南卫视 |
| <img src="logos/%E5%90%89%E6%9E%97%E5%8D%AB%E8%A7%86.png" width="90" alt="吉林卫视"><br>吉林卫视 | <img src="logos/%E8%BE%BD%E5%AE%81%E5%8D%AB%E8%A7%86.png" width="90" alt="辽宁卫视"><br>辽宁卫视 | <img src="logos/%E9%99%95%E8%A5%BF%E5%8D%AB%E8%A7%86.png" width="90" alt="陕西卫视"><br>陕西卫视 | <img src="logos/%E5%86%85%E8%92%99%E5%8F%A4%E5%8D%AB%E8%A7%86.png" width="90" alt="内蒙古卫视"><br>内蒙古卫视 |
| <img src="logos/%E5%B1%B1%E8%A5%BF%E5%8D%AB%E8%A7%86.png" width="90" alt="山西卫视"><br>山西卫视 | <img src="logos/%E9%9D%92%E6%B5%B7%E5%8D%AB%E8%A7%86.png" width="90" alt="青海卫视"><br>青海卫视 | <img src="logos/%E7%94%98%E8%82%83%E5%8D%AB%E8%A7%86.png" width="90" alt="甘肃卫视"><br>甘肃卫视 | <img src="logos/%E5%AE%81%E5%A4%8F%E5%8D%AB%E8%A7%86.png" width="90" alt="宁夏卫视"><br>宁夏卫视 |
| <img src="logos/%E8%A5%BF%E8%97%8F%E5%8D%AB%E8%A7%86.png" width="90" alt="西藏卫视"><br>西藏卫视 | <img src="logos/%E6%96%B0%E7%96%86%E5%8D%AB%E8%A7%86.png" width="90" alt="新疆卫视"><br>新疆卫视 | <img src="logos/%E4%B8%89%E6%B2%99%E5%8D%AB%E8%A7%86.png" width="90" alt="三沙卫视"><br>三沙卫视 | <img src="logos/%E5%8E%A6%E9%97%A8%E5%8D%AB%E8%A7%86.png" width="90" alt="厦门卫视"><br>厦门卫视 |
| <img src="logos/%E5%85%B5%E5%9B%A2%E5%8D%AB%E8%A7%86.png" width="90" alt="兵团卫视"><br>兵团卫视 | <img src="logos/CCTV-4K.png" width="90" alt="CCTV-4K"><br>CCTV-4K | <img src="logos/%E6%B1%9F%E8%8B%8F%E5%8D%AB%E8%A7%864K.png" width="90" alt="江苏卫视4K"><br>江苏卫视4K | <img src="logos/%E5%8C%97%E4%BA%AC%E5%8D%AB%E8%A7%864K.png" width="90" alt="北京卫视4K"><br>北京卫视4K |
| <img src="logos/%E5%B9%BF%E4%B8%9C%E5%8D%AB%E8%A7%864K.png" width="90" alt="广东卫视4K"><br>广东卫视4K | <img src="logos/%E6%B7%B1%E5%9C%B3%E5%8D%AB%E8%A7%864K.png" width="90" alt="深圳卫视4K"><br>深圳卫视4K | <img src="logos/%E6%B5%99%E6%B1%9F%E5%8D%AB%E8%A7%864K.png" width="90" alt="浙江卫视4K"><br>浙江卫视4K | <img src="logos/%E5%9B%9B%E5%B7%9D%E5%8D%AB%E8%A7%864K.png" width="90" alt="四川卫视4K"><br>四川卫视4K |
| <img src="logos/%E6%B9%96%E5%8D%97%E5%8D%AB%E8%A7%864K.png" width="90" alt="湖南卫视4K"><br>湖南卫视4K | <img src="logos/%E4%B8%9C%E6%96%B9%E5%8D%AB%E8%A7%864K.png" width="90" alt="东方卫视4K"><br>东方卫视4K | <img src="logos/%E5%B1%B1%E4%B8%9C%E5%8D%AB%E8%A7%864K.png" width="90" alt="山东卫视4K"><br>山东卫视4K | <img src="logos/%E6%B1%9F%E8%8B%8F%E5%9F%8E%E5%B8%82.png" width="90" alt="江苏城市"><br>江苏城市 |
| <img src="logos/%E6%B1%9F%E8%8B%8F%E7%BB%BC%E8%89%BA.png" width="90" alt="江苏综艺"><br>江苏综艺 | <img src="logos/%E6%B1%9F%E8%8B%8F%E4%BD%93%E8%82%B2%E4%BC%91%E9%97%B2.png" width="90" alt="江苏体育休闲"><br>江苏体育休闲 | <img src="logos/%E6%B1%9F%E8%8B%8F%E5%BD%B1%E8%A7%86.png" width="90" alt="江苏影视"><br>江苏影视 | <img src="logos/%E4%BC%98%E6%BC%AB%E5%8D%A1%E9%80%9A.png" width="90" alt="优漫卡通"><br>优漫卡通 |
| <img src="logos/%E6%B1%9F%E8%8B%8F%E6%96%B0%E9%97%BB.png" width="90" alt="江苏新闻"><br>江苏新闻 | <img src="logos/%E6%B1%9F%E8%8B%8F%E5%9B%BD%E9%99%85.png" width="90" alt="江苏国际"><br>江苏国际 | <img src="logos/%E6%B1%9F%E8%8B%8F%E6%95%99%E8%82%B2.png" width="90" alt="江苏教育"><br>江苏教育 | <img src="logos/%E5%8D%97%E4%BA%AC%E6%96%B0%E9%97%BB%E7%BB%BC%E5%90%88.png" width="90" alt="南京新闻综合"><br>南京新闻综合 |
| <img src="logos/%E5%8D%97%E4%BA%AC%E5%8D%81%E5%85%AB.png" width="90" alt="南京十八"><br>南京十八 | <img src="logos/%E5%8D%97%E4%BA%AC%E5%BD%B1%E8%A7%86.png" width="90" alt="南京影视"><br>南京影视 | <img src="logos/%E5%8D%97%E4%BA%AC%E5%B0%91%E5%84%BF.png" width="90" alt="南京少儿"><br>南京少儿 | <img src="logos/%E9%82%B3%E5%B7%9E%E7%BB%BC%E5%90%88.png" width="90" alt="邳州综合"><br>邳州综合 |
| <img src="logos/%E7%9D%A2%E5%AE%81%E7%BB%BC%E5%90%88.png" width="90" alt="睢宁综合"><br>睢宁综合 | <img src="logos/%E6%B2%9B%E5%8E%BF%E7%BB%BC%E5%90%88.png" width="90" alt="沛县综合"><br>沛县综合 | <img src="logos/%E6%B3%B0%E5%B7%9E%E4%B8%80%E5%A5%97.png" width="90" alt="泰州一套"><br>泰州一套 | <img src="logos/%E7%9B%90%E5%9F%8E%E4%B8%80%E5%A5%97.png" width="90" alt="盐城一套"><br>盐城一套 |
| <img src="logos/%E6%B7%AE%E5%AE%89%E7%BB%BC%E5%90%88.png" width="90" alt="淮安综合"><br>淮安综合 | <img src="logos/%E6%B7%AE%E5%AE%89%E5%85%AC%E5%85%B1.png" width="90" alt="淮安公共"><br>淮安公共 | <img src="logos/%E6%B7%AE%E5%AE%89%E5%BD%B1%E8%A7%86%E5%A8%B1%E4%B9%90.png" width="90" alt="淮安影视娱乐"><br>淮安影视娱乐 | <img src="logos/%E8%B5%A3%E6%A6%86%E7%BB%BC%E5%90%88.png" width="90" alt="赣榆综合"><br>赣榆综合 |
| <img src="logos/%E5%B8%B8%E5%B7%9E%E9%83%BD%E5%B8%82.png" width="90" alt="常州都市"><br>常州都市 | <img src="logos/%E5%B8%B8%E5%B7%9E%E7%94%9F%E6%B4%BB.png" width="90" alt="常州生活"><br>常州生活 | <img src="logos/%E5%B8%B8%E5%B7%9E%E5%85%AC%E5%85%B1.png" width="90" alt="常州公共"><br>常州公共 | <img src="logos/CETV1.png" width="90" alt="CETV1"><br>CETV1 |
| <img src="logos/CETV2.png" width="90" alt="CETV2"><br>CETV2 | <img src="logos/CETV4.png" width="90" alt="CETV4"><br>CETV4 | <img src="logos/%E5%A5%BD%E4%BA%AB%E8%B4%AD%E7%89%A9.png" width="90" alt="好享购物"><br>好享购物 | <img src="logos/%E5%AE%B6%E6%9C%89%E8%B4%AD%E7%89%A9.png" width="90" alt="家有购物"><br>家有购物 |
| <img src="logos/%E5%A4%AE%E5%B9%BF%E8%B4%AD%E7%89%A9.png" width="90" alt="央广购物"><br>央广购物 | <img src="logos/%E4%BC%98%E8%B4%AD%E7%89%A9.png" width="90" alt="优购物"><br>优购物 | <img src="logos/%E8%B4%A2%E5%AF%8C%E5%A4%A9%E4%B8%8B.png" width="90" alt="财富天下"><br>财富天下 | <img src="logos/%E5%BF%AB%E4%B9%90%E5%9E%82%E9%92%93.png" width="90" alt="快乐垂钓"><br>快乐垂钓 |
| <img src="logos/%E8%8C%B6%E9%A2%91%E9%81%93.png" width="90" alt="茶频道"><br>茶频道 | <img src="logos/%E6%A2%A8%E5%9B%AD%E9%A2%91%E9%81%93.png" width="90" alt="梨园频道"><br>梨园频道 | <img src="logos/%E6%AD%A6%E6%9C%AF%E4%B8%96%E7%95%8C.png" width="90" alt="武术世界"><br>武术世界 | <img src="logos/%E6%96%87%E7%89%A9%E5%AE%9D%E5%BA%93.png" width="90" alt="文物宝库"><br>文物宝库 |
| <img src="logos/%E4%B9%A6%E7%94%BB%E9%A2%91%E9%81%93.png" width="90" alt="书画频道"><br>书画频道 | <img src="logos/%E9%87%91%E9%B9%B0%E7%BA%AA%E5%AE%9E.png" width="90" alt="金鹰纪实"><br>金鹰纪实 | <img src="logos/%E4%B8%AD%E5%9B%BD%E5%A4%A9%E6%B0%94.png" width="90" alt="中国天气"><br>中国天气 | <img src="logos/%E4%B8%9C%E6%96%B9%E8%B4%A2%E7%BB%8F.png" width="90" alt="东方财经"><br>东方财经 |
| <img src="logos/%E6%B3%95%E6%B2%BB%E5%A4%A9%E5%9C%B0.png" width="90" alt="法治天地"><br>法治天地 | <img src="logos/%E7%94%9F%E6%B4%BB%E6%97%B6%E5%B0%9A.png" width="90" alt="生活时尚"><br>生活时尚 | <img src="logos/%E9%83%BD%E5%B8%82%E5%89%A7%E5%9C%BA.png" width="90" alt="都市剧场"><br>都市剧场 | <img src="logos/%E5%B1%B1%E4%B8%9C%E6%95%99%E8%82%B2%E5%8D%AB%E8%A7%86.png" width="90" alt="山东教育卫视"><br>山东教育卫视 |
| <img src="logos/%E5%8D%A1%E9%85%B7%E5%B0%91%E5%84%BF.png" width="90" alt="卡酷少儿"><br>卡酷少儿 | <img src="logos/%E6%AC%A2%E7%AC%91%E5%89%A7%E5%9C%BA4K.png" width="90" alt="欢笑剧场4K"><br>欢笑剧场4K | <img src="logos/%E6%B8%B8%E6%88%8F%E9%A3%8E%E4%BA%91.png" width="90" alt="游戏风云"><br>游戏风云 | <img src="logos/%E9%87%91%E9%B9%B0%E5%8D%A1%E9%80%9A.png" width="90" alt="金鹰卡通"><br>金鹰卡通 |
| <img src="logos/%E5%8A%A8%E6%BC%AB%E7%A7%80%E5%9C%BA.png" width="90" alt="动漫秀场"><br>动漫秀场 | <img src="logos/%E4%B9%90%E6%B8%B8.png" width="90" alt="乐游"><br>乐游 | <img src="logos/%E5%9B%9B%E6%B5%B7%E9%92%93%E9%B1%BC.png" width="90" alt="四海钓鱼"><br>四海钓鱼 | <img src="logos/%E5%A4%A9%E5%85%83%E5%9B%B4%E6%A3%8B.png" width="90" alt="天元围棋"><br>天元围棋 |
| <img src="logos/%E4%B8%AD%E8%A7%86%E8%B4%AD%E7%89%A9.png" width="90" alt="中视购物"><br>中视购物 | <img src="logos/CGTN.png" width="90" alt="CGTN"><br>CGTN | <img src="logos/CGTN%E4%BF%84%E8%AF%AD.png" width="90" alt="CGTN俄语"><br>CGTN俄语 | <img src="logos/CGTN%E6%B3%95%E8%AF%AD.png" width="90" alt="CGTN法语"><br>CGTN法语 |
| <img src="logos/CGTN%E8%A5%BF%E7%8F%AD%E7%89%99%E8%AF%AD.png" width="90" alt="CGTN西班牙语"><br>CGTN西班牙语 |  |  |  |

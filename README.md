# IPTV 精选直播源（央视/卫视/陕西西安/港台/影视轮播）

更新日期：2026-12-26（北京时间晚间实测）

共 110 条：央视 25、卫视 36、陕西西安 27、港台 6、影视轮播 16。
其中本机 ffprobe 实测通过 85 条（分辨率见下表）；本机未通 25 条，均为陕西/西安地方台与陕西联通源——本机出口不是陕西联通，这类源可能只在联通内网可用，已保留并在频道名标注“本机未通·待联通验证”，请在家里 APTV 上逐个试，能播的留下、不能播的删掉。

## 重点频道结论

- CCTV1综合：找到，实测 1280x720（多源试遍无 1080p 可用源）；另附陕西联通备选源（本机未通，待在家验证，可能是高清）。
- 凤凰卫视中文台/资讯台/香港台：均找到，实测 1280x720，中文台与资讯台各带一条备选。
- 卫视中文台：**未找到**。查了上述全部仓库及 iptv-org，均无此频道可用源；港台组以凤凰三台+台视替代，星空卫视/翡翠台等候选本机全部未通，未放入。
- 陕西卫视：实测 1920x1080；陕西农林卫视 1920x1080。
- 西安新闻综合/西安都市/西安丝路/西安文化影视/西安健康/西安白鸽都市及陕西新闻资讯等地方台：源已找到（西安广电 xiancity.cn、陕西广电 112.46.105.20、陕西移动 dbiptv 等），但本机全部未通，待联通家里验证；另附陕西联通 wasu 源的陕西1–8套。
- 真4K（实测3840x2160）：浙江卫视4K、深圳卫视4K。CCTV4K/CCTV8K 标称超高清，实测只有 1920x1080，已如实标注，不宣称真4K。
- 影视轮播：原 metshop.top 代理已失效(404)，已换 lunbo.ottiptv.cc 同房间号，14个中10个实测能播（周星驰2592x1080、林正英/沈腾1920x1080等）；刘德华/战争/天龙八部/射雕英雄传本机未通未放入；另补6个实测1080p影视轮播房间。轮播房间可能随时下线，每周更新时需复测。
- 未放入的卫视：旅游、兵团、安多、康巴卫视候选源本机全部未通。

## 来源仓库

| 仓库 | 最近更新 | 原始直链 | 说明 |
|---|---|---|---|
| Metruee/IPTV4self | 2026-12-25 | https://raw.githubusercontent.com/Metruee/IPTV4self/main/output/cn.m3u | 每日自动收集+实测优选，本次主力源 |
| peterHchina/iptv | 2026-12-26 | https://peterhchina.github.io/iptv/CNTV-V4.m3u | 央视+卫视+地方+影视；虎牙一起看 https://peterhchina.github.io/iptv/huyayqk.m3u |
| vbskycn/iptv | 2026-12-26 | https://live.zbds.top/tv/iptv4.m3u | 原精选来源，轮播房间号出处 |
| suxuang/myIPTV | 2026-12-10 | https://raw.githubusercontent.com/suxuang/myIPTV/main/ipv4.m3u | 含APTV手机专享.m3u、陕西频道分组、凤凰源 |
| fanmingming/live | 2026-12-26 | https://raw.githubusercontent.com/fanmingming/live/main/tv/m3u/index.m3u | 台标与频道清单 |
| YueChan/Live | 2026-12-22 | https://raw.githubusercontent.com/YueChan/Live/main/IPTV.m3u |  |
| 271611347/iptv-merged | 2026-12-26 | https://raw.githubusercontent.com/271611347/iptv-merged/main/merged.m3u | 每6小时自动合并公开列表 |
| YanG-1989/m3u | 2026-09-18 | https://raw.githubusercontent.com/YanG-1989/m3u/main/Gather.m3u | 含Migu.m3u咪咕源 |
| zuohuadong/shaanxiunicom-iptv | 2024-05-06 | https://raw.githubusercontent.com/zuohuadong/shaanxiunicom-iptv/main/shanxiunicom.m3u | 陕西联通IPTV源(wasu.tv)，本机未通、联通内网可能可用；iptv.m3u含西安台/陕西地方台 |
| iptv-org/iptv | 持续更新 | https://iptv-org.github.io/iptv/countries/cn.m3u |  |

## 实测明细

| 分组 | 频道 | 状态 | 实测分辨率 | 来源 |
|---|---|---|---|---|
| 央视 | CCTV1综合 | 实测通过 | 1280x720 | Metruee/IPTV4self |
| 央视 | CCTV1综合·备选 | 实测通过(备选) | 1280x720 | 271611347/iptv-merged |
| 央视 | CCTV2财经 | 实测通过 | 1280x720 | Metruee/IPTV4self |
| 央视 | CCTV3综艺 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 央视 | CCTV4中文国际 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 央视 | CCTV5体育 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 央视 | CCTV6电影 | 实测通过 | 1280x720 | Metruee/IPTV4self |
| 央视 | CCTV7国防军事 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 央视 | CCTV8电视剧 | 实测通过 | 1920x1080 | peterHchina/iptv |
| 央视 | CCTV9纪录 | 实测通过 | 1920x1080 | 271611347/iptv-merged |
| 央视 | CCTV10科教 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 央视 | CCTV11戏曲 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 央视 | CCTV12社会与法 | 实测通过 | 1280x720 | suxuang/myIPTV APTV专享 |
| 央视 | CCTV13新闻 | 实测通过 | 1920x1080 | 现有精选 iptv-cn-tw.m3u |
| 央视 | CCTV14少儿 | 实测通过 | 1920x1080 | 271611347/iptv-merged |
| 央视 | CCTV15音乐 | 实测通过 | 1920x1080 | 271611347/iptv-merged |
| 央视 | CCTV16奥林匹克 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 央视 | CCTV17农业农村 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 央视 | CCTV5+体育赛事 | 实测通过 | 1280x720 | suxuang/myIPTV APTV专享 |
| 央视 | CCTV4K（标称4K·实测1080p） | 实测通过 | 1920x1080 | 现有精选 iptv-cn-tw.m3u |
| 央视 | CCTV8K（标称8K·实测1080p） | 实测通过 | 1920x1080 | 现有精选 iptv-cn-tw.m3u |
| 央视 | CCTV怀旧剧场 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 央视 | CCTV第一剧场 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 央视 | CCTV风云剧场 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 卫视 | 湖南卫视 | 实测通过 | 1920x1080 | 现有精选 iptv-cn-tw.m3u |
| 卫视 | 湖南卫视·备选 | 实测通过(备选) | 1920x1080 | 现有精选 iptv-cn-tw.m3u |
| 卫视 | 浙江卫视4K | 实测通过 | 3840x2160 | Metruee/IPTV4self |
| 卫视 | 浙江卫视·备选 | 实测通过(备选) | 3840x2160 | suxuang/myIPTV APTV专享 |
| 卫视 | 东方卫视 | 实测通过 | 1920x1080 | 现有精选 iptv-cn-tw.m3u |
| 卫视 | 江苏卫视 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 卫视 | 北京卫视 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 卫视 | 广东卫视 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 卫视 | 深圳卫视4K | 实测通过 | 3840x2160 | suxuang/myIPTV APTV专享 |
| 卫视 | 安徽卫视 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 卫视 | 山东卫视 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 卫视 | 河南卫视 | 实测通过 | 1920x1080 | 271611347/iptv-merged |
| 卫视 | 四川卫视 | 实测通过 | 1920x1080 | 现有精选 iptv-cn-tw.m3u |
| 卫视 | 湖北卫视 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 卫视 | 天津卫视 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 卫视 | 重庆卫视 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 卫视 | 辽宁卫视 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 卫视 | 黑龙江卫视 | 实测通过 | 1920x1080 | 271611347/iptv-merged |
| 卫视 | 吉林卫视 | 实测通过 | 1920x1080 | 271611347/iptv-merged |
| 卫视 | 河北卫视 | 实测通过 | 1920x1080 | 271611347/iptv-merged |
| 卫视 | 江西卫视 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 卫视 | 贵州卫视 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 卫视 | 云南卫视 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 卫视 | 广西卫视 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 卫视 | 东南卫视 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 卫视 | 山西卫视 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 卫视 | 甘肃卫视 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 卫视 | 青海卫视 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 卫视 | 宁夏卫视 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 卫视 | 内蒙古卫视 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 卫视 | 新疆卫视 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 卫视 | 西藏卫视 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 卫视 | 海南卫视 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 卫视 | 延边卫视 | 实测通过 | 1920x1080 | 现有精选 iptv-cn-tw.m3u |
| 卫视 | 厦门卫视 | 实测通过 | 1280x720 | Metruee/IPTV4self |
| 卫视 | 三沙卫视 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 陕西西安 | 陕西卫视 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 陕西西安 | 陕西卫视·备选 | 实测通过(备选) | 1280x720 | suxuang/myIPTV APTV专享 |
| 陕西西安 | 陕西新闻资讯（本机未通·待联通验证） | 本机未通 |  | suxuang/myIPTV ipv4 |
| 陕西西安 | 陕西都市青春（本机未通·待联通验证） | 本机未通 |  | suxuang/myIPTV ipv4 |
| 陕西西安 | 陕西公共（本机未通·待联通验证） | 本机未通 |  | Metruee/IPTV4self |
| 陕西西安 | 陕西生活（本机未通·待联通验证） | 本机未通 |  | zuohuadong/shaanxiunicom-iptv iptv |
| 陕西西安 | 陕西体育休闲（本机未通·待联通验证） | 本机未通 |  | 271611347/iptv-merged |
| 陕西西安 | 陕西西部电影（本机未通·待联通验证） | 本机未通 |  | suxuang/myIPTV ipv4 |
| 陕西西安 | 陕西秦腔（本机未通·待联通验证） | 本机未通 |  | suxuang/myIPTV ipv4 |
| 陕西西安 | 陕西农林卫视 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 陕西西安 | 陕西银龄（本机未通·待联通验证） | 本机未通 |  | suxuang/myIPTV ipv4 |
| 陕西西安 | 西安新闻综合（本机未通·待联通验证） | 本机未通 |  | zuohuadong/shaanxiunicom-iptv iptv |
| 陕西西安 | 西安都市（本机未通·待联通验证） | 本机未通 |  | zuohuadong/shaanxiunicom-iptv iptv |
| 陕西西安 | 西安丝路频道（本机未通·待联通验证） | 本机未通 |  | zuohuadong/shaanxiunicom-iptv iptv |
| 陕西西安 | 西安文化影视（本机未通·待联通验证） | 本机未通 |  | zuohuadong/shaanxiunicom-iptv iptv |
| 陕西西安 | 西安健康（本机未通·待联通验证） | 本机未通 |  | zuohuadong/shaanxiunicom-iptv iptv |
| 陕西西安 | 西安白鸽都市（本机未通·待联通验证） | 本机未通 |  | zuohuadong/shaanxiunicom-iptv iptv |
| 陕西西安 | 西安教育台（本机未通·待联通验证） | 本机未通 |  | zuohuadong/shaanxiunicom-iptv 陕西联通 |
| 港台 | 凤凰卫视中文台 | 实测通过 | 1280x720 | suxuang/myIPTV APTV专享 |
| 港台 | 凤凰卫视中文台·备选 | 实测通过(备选) | 1280x720 | suxuang/myIPTV ipv4 |
| 港台 | 凤凰卫视资讯台 | 实测通过 | 1280x720 | suxuang/myIPTV APTV专享 |
| 港台 | 凤凰卫视资讯台·备选 | 实测通过(备选) | 1280x720 | 271611347/iptv-merged |
| 港台 | 凤凰卫视香港台 | 实测通过 | 1280x720 | suxuang/myIPTV ipv4 |
| 港台 | 台视 | 实测通过 | 1920x1080 | Metruee/IPTV4self |
| 央视 | CCTV1综合·陕西联通备选（本机未通） | 本机未通·陕西联通源 |  | zuohuadong/shaanxiunicom-iptv 陕西联通 |
| 陕西西安 | 陕西卫视·陕西联通备选（本机未通） | 本机未通·陕西联通源 |  | zuohuadong/shaanxiunicom-iptv 陕西联通 |
| 陕西西安 | 陕西1套（陕西联通·本机未通） | 本机未通·陕西联通源 |  | zuohuadong/shaanxiunicom-iptv 陕西联通 |
| 陕西西安 | 陕西2套（陕西联通·本机未通） | 本机未通·陕西联通源 |  | zuohuadong/shaanxiunicom-iptv 陕西联通 |
| 陕西西安 | 陕西3套（陕西联通·本机未通） | 本机未通·陕西联通源 |  | zuohuadong/shaanxiunicom-iptv 陕西联通 |
| 陕西西安 | 陕西4套（陕西联通·本机未通） | 本机未通·陕西联通源 |  | zuohuadong/shaanxiunicom-iptv 陕西联通 |
| 陕西西安 | 陕西5套（陕西联通·本机未通） | 本机未通·陕西联通源 |  | zuohuadong/shaanxiunicom-iptv 陕西联通 |
| 陕西西安 | 陕西6套（陕西联通·本机未通） | 本机未通·陕西联通源 |  | zuohuadong/shaanxiunicom-iptv 陕西联通 |
| 陕西西安 | 陕西7套（陕西联通·本机未通） | 本机未通·陕西联通源 |  | zuohuadong/shaanxiunicom-iptv 陕西联通 |
| 陕西西安 | 陕西8套（陕西联通·本机未通） | 本机未通·陕西联通源 |  | zuohuadong/shaanxiunicom-iptv 陕西联通 |
| 影视轮播 | 周星驰电影 | 实测通过 | 2592x1080 | 虎牙/YY轮播 lunbo.ottiptv.cc（房间号源自现有精选） |
| 影视轮播 | 成龙电影 | 实测通过 | 1280x544 | 虎牙/YY轮播 lunbo.ottiptv.cc（房间号源自现有精选） |
| 影视轮播 | 李连杰电影 | 实测通过 | 1280x720 | 虎牙/YY轮播 lunbo.ottiptv.cc（房间号源自现有精选） |
| 影视轮播 | 林正英电影 | 实测通过 | 1920x1080 | 虎牙/YY轮播 lunbo.ottiptv.cc（房间号源自现有精选） |
| 影视轮播 | 功夫电影 | 实测通过 | 1472x628 | 虎牙/YY轮播 lunbo.ottiptv.cc（房间号源自现有精选） |
| 影视轮播 | 武侠电影 | 实测通过 | 1280x720 | 虎牙/YY轮播 lunbo.ottiptv.cc（房间号源自现有精选） |
| 影视轮播 | 枪战电影 | 实测通过 | 1280x720 | 虎牙/YY轮播 lunbo.ottiptv.cc（房间号源自现有精选） |
| 影视轮播 | 沈腾电影 | 实测通过 | 1920x1080 | 虎牙/YY轮播 lunbo.ottiptv.cc（房间号源自现有精选） |
| 影视轮播 | 古天乐电影 | 实测通过 | 1280x720 | 虎牙/YY轮播 lunbo.ottiptv.cc（房间号源自现有精选） |
| 影视轮播 | 倚天屠龙记 | 实测通过 | 640x480 | 虎牙/YY轮播 lunbo.ottiptv.cc（房间号源自现有精选） |
| 影视轮播 | 爽儿影视轮播 | 实测通过 | 1920x1080 | peterHchina/iptv 虎牙一起看 |
| 影视轮播 | 静静影视轮播 | 实测通过 | 1920x1080 | peterHchina/iptv 虎牙一起看 |
| 影视轮播 | 天天影社轮播 | 实测通过 | 1920x1080 | peterHchina/iptv 虎牙一起看 |
| 影视轮播 | 花花影院轮播 | 实测通过 | 1920x1080 | peterHchina/iptv 虎牙一起看 |
| 影视轮播 | 虎牙八点档轮播 | 实测通过 | 1920x1080 | peterHchina/iptv 虎牙一起看 |
| 影视轮播 | 小雪影视轮播 | 实测通过 | 1920x1080 | peterHchina/iptv 虎牙一起看 |

## 说明

- 实测方法：ffprobe 逐条探测候选源（每频道试多个源，取分辨率最高且能打开的），2026-12-26 晚间。直播源随时可能失效，每周更新1–2次时应重新拉取上表来源并复测。
- 无外语台；CGTN外语频道已剔除。

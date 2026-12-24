# YouTube 视频搜索 API 与评论活跃度

[English](README.en.md) · [OneFeedAPI](README.md)

挑选访谈样本时，比较每千次播放带来的评论数。样例 b 的结果为 15，a 为 8。这个结果可以用来选片。要读具体留言，仍需单独获取评论正文。

## 示例与结果核对

在仓库根目录运行。
```sh
python3 report.py
```
以下是 [样例输入](sample.json) 中的第一条记录。
```json
{
  "id": "a",
  "metrics": {
    "views": 500,
    "comments": 4
  }
}
```
脚本计算结果节选
```json
{
  "id": "b",
  "comments_per_1000_views": 15.0
}
```

## 相关接口与参数

- [YouTube 视频搜索](https://onefeedapi.com/zh/apis/youtube/videos/search/?utm_source=github&utm_medium=referral&utm_campaign=youtube-api&utm_content=reference_zh)

仅使用已授权的公开数据。样例中的记录是虚构的。实时请求可能计费，翻页前请查看单次费用并设置预算。

[免费注册并领取试用额度](https://onefeedapi.com/console/?utm_source=github&utm_medium=referral&utm_campaign=youtube-api&utm_content=guide_zh&capability=youtube.videos.search) · [查看定价](https://onefeedapi.com/zh/pricing/?utm_source=github&utm_medium=referral&utm_campaign=youtube-api&utm_content=guide_zh)

# YouTube 视频搜索 API 与评论活跃度 · YouTube video search API and comment activity

[中文教程](README.zh-CN.md) · [English guide](README.en.md)

[免费注册并领取试用额度](https://onefeedapi.com/console/?utm_source=github&utm_medium=referral&utm_campaign=youtube-api&utm_content=readme_zh&capability=youtube.videos.search) · [查看定价](https://onefeedapi.com/zh/pricing/?utm_source=github&utm_medium=referral&utm_campaign=youtube-api&utm_content=readme_zh) · [Sign up for trial credit](https://onefeedapi.com/en/console/?utm_source=github&utm_medium=referral&utm_campaign=youtube-api&utm_content=readme_en&capability=youtube.videos.search) · [Pricing](https://onefeedapi.com/pricing/?utm_source=github&utm_medium=referral&utm_campaign=youtube-api&utm_content=readme_en)

Rank videos by comments per thousand views. 对比相同关键词下的视频讨论密度。播放量为零或字段缺失时保留未知，不把评论数当作独立评论人数。

[中文接口说明](https://onefeedapi.com/zh/apis/youtube/videos/search/?utm_source=github&utm_medium=referral&utm_campaign=youtube-api) · [API reference](https://onefeedapi.com/apis/youtube/videos/search/?utm_source=github&utm_medium=referral&utm_campaign=youtube-api)

<!-- task-install -->

## 按独立需求统计字幕语言 · Count distinct subtitle requests

[查看技能说明 · Review instructions](https://github.com/onefeedapi/skills/tree/main/youtube-comment-localization)

```sh
npx skills add onefeedapi/skills --skill youtube-comment-localization
```

仅用已有评论。A 两次要求西语字幕，B 一次要求日语字幕。区分三条留言和两位请求者。

Viewer A requests Spanish twice and viewer B requests Japanese once. Report three comments and two distinct requesters. Hide viewer identifiers.

<details>
<summary>其他任务 · Choose one command</summary>

[YouTube 社区帖子互动形式分析 · youtube-community-poll](https://github.com/onefeedapi/skills/tree/main/youtube-community-poll)

`npx skills add onefeedapi/skills --skill youtube-community-poll`

</details>

<!-- /task-install -->

## 本地运行 · Offline demo

Python 3.9+ · No key or installation required. All demo records are synthetic.

```sh
python3 report.py
python3 -m unittest
```

<details><summary>示例输出 · Sample output</summary>

```json
{
  "source": "demo",
  "items_received": 3,
  "report": [
    {
      "id": "b",
      "comments_per_1000_views": 15.0
    },
    {
      "id": "a",
      "comments_per_1000_views": 8.0
    },
    {
      "id": "c",
      "comments_per_1000_views": null
    }
  ],
  "has_more": false,
  "billing": null
}
```
</details>

Use `python3 report.py --input private/page.json` to analyze a saved OneFeedAPI page locally. Keep customer data outside version control. Missing values remain unknown.

## 实时查询 · One paid page

`GET /v1/youtube/videos/search` · `youtube.videos.search`

```json
{
  "query": "coffee brewing"
}
```

Install the [Python SDK](https://github.com/onefeedapi/onefeedapi-python) and set ONEFEED_API_KEY in your local secret manager. Check [current pricing](https://onefeedapi.com/pricing/?utm_source=github&utm_medium=referral&utm_campaign=youtube-api) first. Replace the example input with a public search term.

```sh
python3 -m pip install onefeedapi==0.1.0
python3 report.py --live "coffee brewing" --max-price 0.0134
```

仅显式使用 `--live` 才发起查询。每次运行只取一页，不会自动翻页或重试。上限单位为美元。失败请求不扣费，成功返回空列表可能计费，请核对回执。单页样本不能代表全平台。

Each live run creates a new request. Successful empty pages may use credits. Failed requests are free. Check the receipt before running again. Never share credentials or raw customer records in issues.

**[YouTube 评论密度](https://onefeedapi.com/apis/youtube/videos/search/?utm_source=github&utm_medium=referral&utm_campaign=youtube-api&utm_content=field_note)**

按每千次观看评论数筛选访谈时，先检查评论数字段是否存在。数据缺失和实际零条需要分开统计。

Do not rank videos with missing comment counts as zero engagement.

# YouTube video search API and comment activity

[简体中文](README.zh-CN.md) · [OneFeedAPI](README.md)

For an interview shortlist, video b has 15 comments per thousand views and a has eight. Use the ranking to select videos. Reading viewer questions requires a separate comment lookup.

<!-- task-install -->

## Count distinct subtitle requests

[Review instructions](https://github.com/onefeedapi/skills/tree/main/youtube-comment-localization)

```sh
npx skills add onefeedapi/skills --skill youtube-comment-localization
```

Viewer A requests Spanish twice and viewer B requests Japanese once. Report three comments and two distinct requesters. Hide viewer identifiers.

<details>
<summary>Other tasks — choose one command</summary>

[youtube-community-poll](https://github.com/onefeedapi/skills/tree/main/youtube-community-poll)

`npx skills add onefeedapi/skills --skill youtube-community-poll`

</details>

<!-- /task-install -->

## Try the example and check the result

Run from the repository root.
```sh
python3 report.py
```
First record from the [input fixture](sample.json).
```json
{
  "id": "a",
  "metrics": {
    "views": 500,
    "comments": 4
  }
}
```
Computed report excerpt
```json
{
  "id": "b",
  "comments_per_1000_views": 15.0
}
```

## Endpoint reference

- [YouTube video search](https://onefeedapi.com/apis/youtube/videos/search/?utm_source=github&utm_medium=referral&utm_campaign=youtube-api&utm_content=reference_en)

Use only public data you are authorized to process. Sample records are fictional. Live calls may incur charges. Review the price and set a budget before requesting another page.

[Sign up for trial credit](https://onefeedapi.com/en/console/?utm_source=github&utm_medium=referral&utm_campaign=youtube-api&utm_content=guide_en&capability=youtube.videos.search) · [Pricing](https://onefeedapi.com/pricing/?utm_source=github&utm_medium=referral&utm_campaign=youtube-api&utm_content=guide_en)

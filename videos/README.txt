本地视频存放说明（迈迈爱学习）
================================

把本地 MP4 文件放在这个目录下，网页就能直接播放，不需要联网、不跳转。

推荐目录结构：

  public/videos/
    pinyin/
      a/
        mouth-1.mp4     单韵母 a · 看口型 · 第 1 个
        rhyme-1.mp4     单韵母 a · 听口诀 · 第 1 个
        write-1.mp4     单韵母 a · 学书写 · 第 1 个
      o/
      e/
      ...

放好后，在对应的 JSON（例如 src/data/pinyin/single-vowels.json）里，
把这条视频改成：

  {
    "id": "a-mouth-1",
    "title": "单韵母a 看口型",
    "sourceType": "local_mp4",
    "src": "/videos/pinyin/a/mouth-1.mp4"
  }

注意：
- src 以 /videos/ 开头，对应 public/videos/ 目录（不要写 public）。
- 建议使用 H.264 编码的 MP4，平板浏览器兼容最好。
- 文件名只用英文、数字和短横线，避免中文和空格。
- 可选封面图：同目录放 mouth-1.jpg，并在 JSON 里加 "poster": "/videos/pinyin/a/mouth-1.jpg"。

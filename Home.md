## Welcome to the youtube wiki!
youtube代替さいとです

## 構成
.
├── README.md
├── client
│   ├── Image
│   │   └── linkicon.png
│   ├── index.html
│   ├── package-lock.json
│   ├── package.json
│   ├── src
│   │   ├── App.vue
│   │   ├── components
│   │   │   ├── Comment.vue　・・・watch?v=のページのコメ欄
│   │   │   ├── HeaderSearch.vue　・・・上の検索バーとホームボタン
│   │   │   ├── Playlist.vue　・・・プレイリスト表示用　displayType 'channel','default','watch'で見た目変わる
│   │   │   ├── StreamPlayer.vue　・・・watch?v=の動画再生用
│   │   │   └── VideoList.vue　・・・ルートページと検索結果の表示用
│   │   ├── main.js
│   │   ├── router
│   │   │   └── index.js
│   │   └── views
│   │       ├── ChannelView.vue　・・・チャンネルページ(/channel/ID)
│   │       ├── HomeView.vue　・・・ルートページ(/)
│   │       ├── SearchView.vue　・・・検索結果ページ(/search)
│   │       └── VideoPlayer.vue　・・・動画再生ページ(/watch?v=ID)
│   └── vite.config.js
├── package-lock.json
├── package.json
└── server
    ├── index.js
    ├── routes
    │   ├── channel.js
    │   ├── comment.js
    │   ├── fallback.js
    │   ├── playlist.js
    │   ├── search.js
    │   ├── stream-url.js
    │   ├── suggest.js
    │   └── video.js
    └── yt-img.js
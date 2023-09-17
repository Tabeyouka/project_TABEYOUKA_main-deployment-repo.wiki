# 🍙 [食べようか]()

<div align="center" style="display:flex;">
    <img src="https://github.com/Tabeyouka/project_TABEYOUKA_main-deployment-repo/assets/55650732/28147e3e-bcac-4d2f-b393-a0101875a207" width="100" alt="logo"/>
</div>

> 福岡で食べようか！

---
<br>

# 1. サービス紹介
> [食べログ](https://tabelog.com/kr)の短所を補完するため、企画した日本のレストラン情報、レビューサービスです。
---
<br>

# 2. チームメンバー紹介
|                                         [キム・ユミン](https://github.com/yuminn-k)                                          |                                         [チョ・ヒョンジュン](https://github.com/JOHYEONJUN39)                                          |                                         [キム・ヒョン](https://github.com/Hyn2)                                          |                                         [イ・ジュヒョン](https://github.com/d556f8)                                    
| :--------------------------------------------------------------------------------------: | :--------------------------------------------------------------------------------------: | :--------------------------------------------------------------------------------------: | :-------------------------------------------------------------------------------------: |
| <img src="https://avatars.githubusercontent.com/u/55650732?v=4" width=400px alt="ユミン"/> | <img src="https://avatars.githubusercontent.com/u/93760720?v=4" width=400px alt="ヒョンジュン"/> | <img src="https://avatars.githubusercontent.com/u/125263770?v=4" width=400px alt="ヒョン"> | <img src="https://avatars.githubusercontent.com/u/64972038?v=4" width=400px alt="ジュヒョン"/> | 
|                       Project Leader                        |                            Frontend                            |                            Full-Stack                            |                          Full-Stack                          

### チーム文化は全部で11種類あり、継続的に補完しています!
1. **言葉を惜しむと :poop: になる。**  
良いアイデアがあっても、言わなければ誰も知りません。たとえ確信のない意見だったとしても、チームにインスピレーションを与えることができます。
2. **ローリングロール (Rolling Role)**  
役割を交代することで、一人がずっと難しい役割、あるいは簡単な役割をすることはありません。
3. **根拠があるのか？あるのかよ！**  
あなたが意見を述べるときは、根拠を示してください。根拠がなければ、意見に対して同僚はあなたの意見に同意しにくいです。
4. **遅刻は財布を奪う。**  
あなたの遅刻はあなたの財布を泣かせます。 1回の遅刻であなたが会食の席で支払う金額は1+1/5+1になります。
5. **映像より実物の方が綺麗ですね〜**  
会える場合は、会って仕事を進めましょう。非対面で行う場合よりも、対面で行う方が楽しいです。
6. **あ、そうだったんだ～、あれは嫌だったんだ～**  
感情の振り返りは重要です。お互いの感情を共有することで、チームはより和やかになり、結束が強まります。
7. **会議の中心でご飯を叫ぶ :raising_hand:‍**  
あなたの意見は尊重されるべきです。 目をつぶらずにあなたの意見を言ってください。ご飯の時間ですか？ 全チームメンバーがフォローします。
8. **TRT (Try, Refactor, Throw your table)**  
一度やってみろ、そしてもう一度やってみろ、Just Do It! ダメなら、すべてのチームメンバーに自分の状況を共有する。試してみることを恐れないでください。
9. **あなたの頭を信じるな、あなたの字を信じろ。**  
記録は大切です。いくら会議で良い意見が出ても、整理しないとすぐに飛んでしまうアイデアです。整理して共有する習慣を身につけましょう。
10. **最善を尽くせば、全宇宙（チームメンバー）があなたを助けてくれるでしょう。**  
チームメンバーが一生懸命何かをする場合、他のチームメンバーがそれを無視することはありません。
11. **言葉が短い...よ？**  
会議は公の場です。お互いに敬語と敬語を使えば、会議が感情的な方向に偏ることはありません。
---
<br>

# 3. 気にしていたとこ

1. **UI改善**  
テキストが多く、読みやすさが不便な欠点を改善しようとしました。
2. **オープンAPIの導入でレストランの情報収集方法改善**  
従来はクロールでレストラン情報を取得していましたが、hotpepperオープンAPIを活用してより多様な情報を取得できるように改善しました。
3. **Googleソーシャルログイン導入**  
ログイン方式をGoogleソーシャルログインに変更することで、ユーザーの立場で別途の会員登録プロセスなしで簡単にログインできるように改善しました。

---
<br>

# 4. コア機能
* レストランの情報を提供します。
    * 食堂名, イメージ, 位置などを提供します。
* レストランを検索することができます。
    * ユーザーの位置、ジャンルなどを通じて検索できます。
* レストランのレビューを書くことができます。
    * マイページで自分が書いたレビューを確認することができ、他のユーザーのレビューを確認することも可能です。
---
<br>

# 5. Figma試案
<img width="1195" alt="figma" src="https://github.com/Tabeyouka/project_TABEYOUKA_main-deployment-repo/assets/55650732/7bf02d36-698a-4ab1-bbc4-76d1e2da774c">

---
<br>

# 6. プロジェクト構造
<p align="center"><img src=""></p>

---
<br>

# 7. 技術スタック

### フロントエンド
![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![MUI](https://img.shields.io/badge/MUI-%230081CB.svg?style=for-the-badge&logo=mui&logoColor=white)

### バックエンド
![Laravel](https://img.shields.io/badge/laravel-%23FF2D20.svg?style=for-the-badge&logo=laravel&logoColor=white)
![MySQL](https://img.shields.io/badge/mysql-%2300f.svg?style=for-the-badge&logo=mysql&logoColor=white)

### 配布
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)
> +AWS EC2
> AWS S3
---
<br>

# 8. Git Branch 戦略
```markdown

# main
# develop
# feature

```
---
<br>

# 9. Commit Message コンベンション
```markdown

# ✨ feat : 新機能のコミット
# 🐛 fix : バグ修正のためのコミット
# 👷 build : ビルド関連ファイル修正のコミット
# 🔨 chore : その他細かい修正のコミット(その他変更)
# 💚 ci : CI関連設定修正のコミット
# 📝 docs : ドキュメント修正のコミット
# 💄 style : UIスタイルに関するコミット
# 🎨 refactor : コードのリファクタリングに対するコミット
# ✅ test : テストコードの修正に対するコミット
# 🎉 init : プロジェクト開始のコミット
# 🔖 release: リリースへのコミット
# ➕ plus : add dependency
# ➖ minus : remove dependency

```

# 10. API文書

```markdown
[Like]

- 리뷰 공감취소
    - endpoint: /api/review/unlike
    - body: review_id: 7, user_id: [laravel1@gmail.com](mailto:laravel1@gmail.com)
    - method: DELETE
    - returns:
- 리뷰 공감
    - endpoint: /api/review/like
    - body: review_id: 2, user_id: [laravel1@gmail.com](mailto:laravel1@gmail.com)
    - method: POST
    - returns:

[Recommendation]

- 사용자 성향에 따른 가게 추천 기능
    - endpoint: /api/recommend/{user_id}
    - params: user_id: [laravel1@gmail.com](mailto:laravel1@gmail.com)
    - method: GET
    - returns:

[Restaurant]

- 特定店舗情報照会
    - endpoint: /api/restaurant/{id}
    - params: id: J001259270
    - method: GET
    - returns:
- レストランの追加
    - endpoint: /api/restaurant
    - body: id, score
    - method: POST
    - returns:
- ユーザーの位置情報に基づく店舗検索機能
    - endpoint: /api/restaurant/J001051651
    - method: GET
    - returns:
- 店舗情報検索機能
    - endpoint: /api/search
    - params: genre: G001, area: Y010, name: 個室居酒屋 いろり屋 iroriya 東京駅八重洲店
    - method: GET
    - returns:

[Search]

- 店舗検索機能（ジャンル、大地域、中規模地域、店舗名、検索数などを選択して店舗検索が可能）
    - endpoint: /api/search
    - params: genre: G001, area: Z011, name: 個室居酒屋 いろり屋 iroriya 東京駅八重洲店, lat, lng, start, count
    - method: GET
    - returns:
- ユーザーの位置情報に基づく店舗検索機能
    - endpoint: /api/search/nby
    - params: lat: 34.67, lng: 135.52
    - method: GET
    - returns:

[Review]

- 詳細レビュー照会 (user_id)
    - endpoint: /api/review
    - params: user_id: [justin010129@gmail.com](mailto:justin010129@gmail.com)
    - method: GET
    - returns:
- レビュー作成
    - endpoint: /api/review/
    - body: score: 5, restaurant_id: 1, user_id: [laravel1@gmail.com](mailto:laravel1@gmail.com), content: 맛있어요
    - method: POST
    - returns:
- レビュー範囲照会
    - endpoint: /api/reviews
    - params: count: 20, page: 1
    - method: GET
    - returns:
- 詳細レビュー照会 (review_id)
    - endpoint: /api/review
    - params: review_id: 22
    - method: GET
    - returns:
- レビュー写真照会
    - endpoint: /api/review/images
    - params: review_id: 1
    - method: GET
    - returns:
- レビュー写真のアップロード
    - endpoint: /api/review/image
    - body: image
    - method: POST
    - returns:
- 詳細レビュー照会 (restaurant_id)
    - endpoint: /api/review
    - params: restaurant_id: J001259270
    - method: GET
    - returns:

[User]

- ユーザー情報の修正
    - endpoint: /api/user
    - body: idToken, profile_image, nickname
    - method: POST
    - returns:
- ユーザー情報の読み込み
    - endpoint: /api/user
    - method: GET
    - returns:
- 退会
    - endpoint: /api/user
    - method: DELETE
    - returns:
- 新規/既存ユーザーログイン
    - endpoint: /api/user
    - body: idToken
    - method: POST
    - returns:

[Follows]

- フォロワーの呼び出し
    - endpoint: /api/following
    - query / params: user_id
    - returns:
- フォロワーの呼び出し
    - endpoint: /api/follower
    - query / params: user_id
    - returns:

[Story]

- ユーザーストーリーリストの読み込み
    - endpoint: /api/storylist
    - query / params: user_id
    - returns:
- 特定のストーリーリスト情報の読み込み
    - endpoint: /api/storylist/{id}
    - query / params:
    - returns:
- ストーリーリストの作成
    - endpoint: /api/storylist
    - query / params: user_id, story_name, review_list (배열)
    - returns:
- ストーリーリストの修正
    - endpoint: /api/storylist
    - query / params: id, story_name, review_list
    - returns:
- 特定のストーリーリスト ストーリー（レビュー）の読み込み
    - endpoint: /api/story
    - query / params: story_list_id
    - returns:
```
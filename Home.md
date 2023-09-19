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
|                                         [キム・ユミン](https://github.com/yuminn-k)                                          |                                         [ジョ・ヒョンジュン](https://github.com/JOHYEONJUN39)                                          |                                         [キム・ヒョン](https://github.com/Hyn2)                                          |                                         [イ・ジュヒョン](https://github.com/d556f8)                                    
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
  ![](https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExYXoyM2k1cW9venhqeDZzMmRmN2w5OW51bXQwaHlzam4zeTFkOWdyayZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/Yk2sf52zEiIWKkje96/giphy.gif)

---
<br>

# 4. 機能
### レストランの情報を提供します。  
* 食堂名, イメージ, 位置などを提供します。  
![가게정보](https://github.com/Tabeyouka/project_TABEYOUKA_main-deployment-repo/assets/93760720/9fd07e37-504f-40d9-87a4-37d7b22086e1)  
### レストランを検索することができます。  
* 現在地を基盤に情報を検索。  
    * テスト環境が韓国なので検索結果がございません。  
![현재위치](https://github.com/Tabeyouka/project_TABEYOUKA_main-deployment-repo/assets/93760720/89ec69f5-7667-4718-80e4-1a10eca2e1e2)
* エリア名を基盤に情報を検索。  
    * 都道府県を検索し、地域を選択することができます。  
![지역이름 검색](https://github.com/Tabeyouka/project_TABEYOUKA_main-deployment-repo/assets/93760720/fc960207-b767-4b16-a4e9-379906b39328)
* 都道府県を基盤に情報を検索。  
    * 都道府県を選択し、地域を選択することができます。  
![지역이름 선택](https://github.com/Tabeyouka/project_TABEYOUKA_main-deployment-repo/assets/93760720/0f46b4c0-5341-47cd-b12c-02a521f0fd8a)
* カテゴリーを基盤に情報を検索。  
    * 食べたいメニューがあればカテゴリー利用をおすすめします。  
![카테고리 검색](https://github.com/Tabeyouka/project_TABEYOUKA_main-deployment-repo/assets/93760720/a44d099e-0b15-47d3-81bb-c9ac38aa9a9c)
* 店に名前を基盤に情報を検索。  
     * 店の名前をご存知なら検索してみましょう。  
![가게이름 검색](https://github.com/Tabeyouka/project_TABEYOUKA_main-deployment-repo/assets/93760720/ab4f91ca-25a9-4220-a7c5-bea356eb21d4)  
* スクロールを下ろすと新しく情報をもらう。  
  * スクロールを最下段におろしたら次の情報を要請します。  
![무한스크롤](https://github.com/Tabeyouka/project_TABEYOUKA_main-deployment-repo/assets/93760720/19f01705-026f-475e-9ffe-87312a270779)  
* 新しい条件で情報を再検索。  
  * 検索結果から新しい条件で検索することができます。  
![재검색](https://github.com/Tabeyouka/project_TABEYOUKA_main-deployment-repo/assets/93760720/fbaac046-61e0-4ab8-a086-231d8ab9a110)  
* グーグルマップに店が表示される。  
  * 検索結果をグーグルマップに表示し、店の位置を見たり店の情報を見ることができます。  
![지도로 검색](https://github.com/Tabeyouka/project_TABEYOUKA_main-deployment-repo/assets/93760720/024af576-66ad-417d-b0c9-bfdf4770505a)  
* レストランのレビューを書くことができます。
    * マイページで自分が書いたレビューを確認することができ、他のユーザーのレビューを確認することも可能です。
    ![](https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExenc3dzlkZDN3dDhuYWthYTdteDBnb20xd3g0cmV1dDZrNDhpeTJkaiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/4fpXMO7liO8oKhNAPo/giphy.gif)
* プロフィルページ
    * 過去に登録したレビュー、そしてレビューを残したお店の情報をGoogleマップを通して見ることができます。
![](https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExamowZzRrZ2w5amg1bHg1MmUzdXNpMWFlZDdnc3drYmdyazM2eGl6diZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/mOcPqD1f94djriKS61/giphy.gif)

---
<br>

# 5. Figma試案
<img width="1195" alt="figma" src="https://github.com/Tabeyouka/project_TABEYOUKA_main-deployment-repo/assets/55650732/7bf02d36-698a-4ab1-bbc4-76d1e2da774c">

---
<br>

# 6. ERD設計
<img width="1061" alt="스크린샷 2023-09-17 오후 1 44 06" src="https://github.com/Tabeyouka/project_TABEYOUKA_main-deployment-repo/assets/55650732/ce791a9b-e22d-472c-8d61-834f654d610a">

---
<br>

# 7. プロジェクト構造
![structure](https://github.com/Tabeyouka/.github/assets/55650732/0cf282b4-555d-484c-8fe6-82a1016c77ba)

---
<br>

# 8. 技術スタック

### フロントエンド
![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![MUI](https://img.shields.io/badge/MUI-%230081CB.svg?style=for-the-badge&logo=mui&logoColor=white)

### バックエンド
![Laravel](https://img.shields.io/badge/laravel-%23FF2D20.svg?style=for-the-badge&logo=laravel&logoColor=white)
![MySQL](https://img.shields.io/badge/mysql-%2300f.svg?style=for-the-badge&logo=mysql&logoColor=white)

### 配布
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/nginx-%23009639.svg?style=for-the-badge&logo=nginx&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)
> +AWS EC2
> AWS S3

### コラボレーションツール
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![Figma](https://img.shields.io/badge/figma-%23F24E1E.svg?style=for-the-badge&logo=figma&logoColor=white)
![Notion](https://img.shields.io/badge/Notion-%23000000.svg?style=for-the-badge&logo=notion&logoColor=white)
![Visual Studio Code](https://img.shields.io/badge/Visual%20Studio%20Code-0078d7.svg?style=for-the-badge&logo=visual-studio-code&logoColor=white)
![Gather](https://img.shields.io/badge/gather-%23007ACC.svg?style=for-the-badge&logo=ros&logoColor=white)
---
<br>

# 9. Git Branch 戦略
```markdown

# main
# develop
# feature

```
---
<br>

# 10. Commit Message コンベンション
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

# 11. API文書

```markdown
[Like]
- レビューいいねキャンセル
    - endpoint: /api/review/unlike
    - body: `review_id`,　`user_id`
    - method: DELETE
- レビューいいね
    - endpoint: /api/review/like
    - body: `review_id`,　`user_id`
    - method: POST


[Recommendation]
- ユーザー属性に応じたお店推薦機能
    - endpoint: /api/recommend/{user_id}
    - params: `user_id`
    - method: GET


[Restaurant]
- 特定店舗情報照会
    - endpoint: /api/restaurant/{id}
    - params: `id`
    - method: GET
- レストランの追加
    - endpoint: /api/restaurant
    - body: `id`, `score`
    - method: POST
- ユーザーの位置情報に基づく店舗検索機能
    - endpoint: /api/restaurant/{restaurant_id}
    - params: `restaurant_id`
    - method: GET
- 店舗情報検索機能
    - endpoint: /api/search
    - params: `genre`, `area`, `name`
    - method: GET


[Search]
- 店舗検索機能（ジャンル、大地域、中規模地域、店舗名、検索数などを選択して店舗検索が可能）
    - endpoint: /api/search
    - query: `genre`, `area`, `name`, `lat`, `lng`, `start`, `count`
    - method: GET
- ユーザーの位置情報に基づく店舗検索機能
    - endpoint: /api/search/nby
    - query: `lat`, `lng`
    - method: GET


[Review]
- 詳細レビュー照会 (user_id)
    - endpoint: /api/review
    - query: `user_id`
    - method: GET
- レビュー作成
    - endpoint: /api/review
    - body: `score`, `restaurant_id`, `user_id`, `content`
    - method: POST
- レビュー範囲照会
    - endpoint: /api/reviews
    - query: `count`, `page`
    - method: GET
- 詳細レビュー照会 (review_id)
    - endpoint: /api/review
    - query: `review_id`
    - method: GET
- レビュー写真照会
    - endpoint: /api/review/images
    - query: `review_id`
    - method: GET
- レビュー写真のアップロード
    - endpoint: /api/review/image
    - body: `image`
    - method: POST
- 詳細レビュー照会 (restaurant_id)
    - endpoint: /api/review
    - query: `restaurant_id`
    - method: GET


[User]
- ユーザー情報の修正
    - endpoint: /api/user
    - body: `idToken`, `profile_image`, `nickname`
    - method: POST
- ユーザー情報の読み込み
    - endpoint: /api/user
    - query: `user_id`
    - method: GET
- 退会
    - endpoint: /api/user
    - query: `id`
    - method: DELETE
- 新規/既存ユーザーログイン
    - endpoint: /api/user
    - body: `idToken`
    - method: POST


[Follows]
- フォロワーの呼び出し
    - endpoint: /api/following
    - query / params: `user_id`
- フォロワーの呼び出し
    - endpoint: /api/follower
    - query / params: `user_id`


[Story]
- ユーザーストーリーリストの読み込み
    - endpoint: /api/storylist
    - query / params: `user_id`
- 特定のストーリーリスト情報の読み込み
    - endpoint: /api/storylist/{id}
    - query / params:　`id`
- ストーリーリストの作成
    - endpoint: /api/storylist
    - query / params: `user_id`, `story_name`, `review_list(配列)`
- ストーリーリストの修正
    - endpoint: /api/storylist
    - query / params: `id`, `story_name`, `review_list`
- 特定のストーリーリスト ストーリー（レビュー）の読み込み
    - endpoint: /api/story
    - query / params: `story_list_id`
```
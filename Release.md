リリース
========

※ WWA Wing Team のメンバー向けドキュメントです。

このページは、v3.2.3以降のWWA Wingのリリースフローについて記述します。

## 通常リリース
- Pull Request を作成
  - 通常リリースの場合: master <- develop
  - hotfix の場合: master <- 作成したhotfixブランチ
- Wing Team 内でコードレビューを実施, 1名以上のApproveを得る
- 上げるバージョン`{major, minor, patch, pre}` を決める。
- マニュアルに更新内容を記述する。
- マニュアルの変更をコミットする。
- `npm run publish:all` を リポジトリの root で実行
- 上げるバージョン `{major, minor, patch, pre}` を選ぶ（将来的には、コミットメッセージを見て自動で上げるようにしたい。）
- (npm に publish される)
- コミットとタグが生成されるので developブランチへ push ※タグpushを忘れない
- Pull Request を master ブランチにマージ
- (hotfixの場合は、リリース終了後、適宜developブランチへのバックポートを実施)
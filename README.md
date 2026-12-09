# untitled-scenario

プロジェクトセカイのシナリオ（scenario）アセットを配置するリポジトリ。

## 子リポジトリへの分割

容量と参照のしやすさのため、background・movie・effectは内容ごとに分けた子リポジトリへ配置しています。

| 対象 | リポジトリ | 配信 |
|---|---|---|
| background-s-0001-0300 | [untitled-scenario-background-s-0001-0300](https://github.com/Untitled-World/untitled-scenario-background-s-0001-0300) | https://untitled-world.github.io/untitled-scenario-background-s-0001-0300/ |
| background-s-0301-0600 | [untitled-scenario-background-s-0301-0600](https://github.com/Untitled-World/untitled-scenario-background-s-0301-0600) | https://untitled-world.github.io/untitled-scenario-background-s-0301-0600/ |
| background-s-0601-0900 | [untitled-scenario-background-s-0601-0900](https://github.com/Untitled-World/untitled-scenario-background-s-0601-0900) | https://untitled-world.github.io/untitled-scenario-background-s-0601-0900/ |
| background-a | [untitled-scenario-background-a](https://github.com/Untitled-World/untitled-scenario-background-a) | https://untitled-world.github.io/untitled-scenario-background-a/ |
| background-h | [untitled-scenario-background-h](https://github.com/Untitled-World/untitled-scenario-background-h) | https://untitled-world.github.io/untitled-scenario-background-h/ |
| background-rest | [untitled-scenario-background-rest](https://github.com/Untitled-World/untitled-scenario-background-rest) | https://untitled-world.github.io/untitled-scenario-background-rest/ |
| movie-link | [untitled-scenario-movie-link](https://github.com/Untitled-World/untitled-scenario-movie-link) | https://untitled-world.github.io/untitled-scenario-movie-link/ |
| movie-link2 | [untitled-scenario-movie-link2](https://github.com/Untitled-World/untitled-scenario-movie-link2) | https://untitled-world.github.io/untitled-scenario-movie-link2/ |
| movie-link3 | [untitled-scenario-movie-link3](https://github.com/Untitled-World/untitled-scenario-movie-link3) | https://untitled-world.github.io/untitled-scenario-movie-link3/ |
| movie-unit | [untitled-scenario-movie-unit](https://github.com/Untitled-World/untitled-scenario-movie-unit) | https://untitled-world.github.io/untitled-scenario-movie-unit/ |
| effect | [untitled-scenario-effect](https://github.com/Untitled-World/untitled-scenario-effect) | https://untitled-world.github.io/untitled-scenario-effect/ |

## このリポジトリに直接配置しているもの

actionset・special・unitstory・profile・tutorial_storyの小物グループ（全77バンドル）は、このリポジトリへ直接配置しています。

- バンドル名のフォルダへ、そのバンドルに含まれるファイルをそのままの名前で置いています
- `bundles/`フォルダに、バンドル本体（復号済みのファイル）もそのまま置いています
- `index.json`に、全ファイルのパス・SHA-256・サイズの一覧があります
- `repo.json`に、このリポジトリの種別とURLの組み立て方が書いてあります

配信はGitHub Pages経由です（https://untitled-world.github.io/untitled-scenario/）。

アセットバージョン：7.1.0.95

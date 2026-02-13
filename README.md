# Python Docker API テンプレート

FastAPI を使った最低限の API を Docker で動かすためのテンプレートです。  
開発時はホットリロード付きで起動し、コード変更が即反映されます。

---

## Dockerとは

静的な設計図であるDocker Imageをもとに、  ホストOSのプロセス・リソース・ネットワークを分離して、  動的に隔離された実行環境（container）としてアプリを起動する仕組み。
一般的なVMもホストのリソースを使うが、VMはOS単位、Dockerはプロセス単位で仮想化している。

### Docker Imageとは

仮想環境を作るための設計図のこと。DockerのImageは環境非依存（再利用可能）であることが前提。これはどのような環境を持つPCでも動かせるような設計となる。そのため「ホストのパス・使用ポート番号の割当・環境変数の設定」のような実行時設定はdocker-composeやdocker runで注入する。

### Appendix: 用語と関係性について
![用語と関係性について](readme_images/docker_tutorial.jpg)

---

## クイックスタート

```bash
docker compose up --build
```

起動後、以下で動作確認できます。

- **API**: http://localhost:8000
- **ドキュメント**: http://localhost:8000/docs
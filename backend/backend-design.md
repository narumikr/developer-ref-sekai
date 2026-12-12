# バックエンド設計ガイドライン

- 技術スタック
  - **言語**: Python
  - **フレームワーク**: FastAPI
  - **バリデーション・スキーマ**: Pydantic
  - **ORM**: SQLAlchemy
  - **マイグレーション**: Alembic
  - **DB**: PostgreSQL
- ディレクトリ構成
  - レイヤーを最上位のディレクトリとし、`app/`配下に`views`, `adapter`, `application`, `contexts`(domain層)を配置する
  - domain層のみ、境界づけられたコンテキスト(業務のまとまり)ごとに`contexts/{context}/`で分割する。どのコンテキストにも属さない実装は`contexts/shared/`に配置する
    - コンテキストは集約よりも粗い業務のまとまりとし、1つのコンテキストに複数の集約を含んでよい。コンテキスト間の参照が頻繁に必要になる場合は、コンテキストの統合を検討する
    - コンテキスト配下はファイル名のサフィックスでコンポーネントを識別する(例: `contexts/catalog/artist_service.py`)。規模が大きくなった場合はコンポーネントごとのサブディレクトリを作成してよい
    - 他のコンテキストに公開する型は、コンテキストの公開窓口(`contexts/{context}/__init__.py`)でエクスポートする
  - application層とadapter層はアプリケーション全体で1つとし、配下にコンポーネントごとのディレクトリを作成する(例: `application/usecase/register_artist_usecase.py`, `adapter/controller/artist_controller.py`)
    - 複数のコンテキストにまたがるユースケースやUnit of Workもapplication層に配置する
  - views層は画面ごとに`views/{page_name}/`を作成する。ディレクトリ名はPythonのパッケージとしてimportできるよう`snake_case`とする(URLパスは`kebab-case`のまま)
  - アプリケーションの起動処理(ルーター・例外ハンドラの登録など)は`main.py`に、設定・DB接続・ロギングなどの共通基盤は`core/`に配置する
  - ディレクトリ構成の例

    ```
    app/
    ├── main.py                    # 構成ルート(ルーター・例外ハンドラの登録)
    ├── core/                      # 共通基盤(設定・DB接続・ロギング)
    ├── views/
    │   └── {page_name}/           # controller, schema, mapper
    ├── adapter/
    │   ├── controller/
    │   ├── schema/
    │   ├── mapper/
    │   ├── dependency/
    │   ├── exception_handler/
    │   └── infrastructure/
    ├── application/
    │   ├── usecase/
    │   ├── dto/
    │   ├── converter/
    │   ├── port/
    │   ├── unit_of_work/
    │   └── exception/
    └── contexts/                  # domain層
        ├── shared/                # BusinessError, Moneyなどどのコンテキストにも属さない型
        └── {context}/             # model, repository, service, exception
            └── __init__.py        # 公開窓口(他のコンテキストに公開する型のみエクスポート)
    ```
- アーキテクチャレイヤー
  - **レイヤー構成**: views, adapter, application, domain
    - 同一レイヤーへの参照を許可
      - ただしcontexts/shared/からcontexts/{context}/への参照は許可しない
      - contexts/{context}/間の参照は、参照先コンテキストの公開窓口(`__init__.py`)からのimportに限り許可する
        - 公開窓口でエクスポートしてよいのは、IDの値オブジェクトなど他のコンテキストが参照する値に限る。エンティティ・service・repositoryは公開しない
        - コンテキスト間の依存は一方向とし、循環させない
        - ID以外の連携(他コンテキストのデータを使った判定など)はapplication層のユースケースで行う
      - 多くのコンテキスト(目安として3つ以上)から参照される型に限り、contexts/shared/に移してよい。迷った場合は移さない
      - views/{page_name}/間の参照は許可しない
    - viewsからapplicationへの参照を許可
    - viewsからdomainへの参照を許可
    - viewsからadapterへの参照は、adapterのdependencyコンポーネント(認証依存・ユースケースの組み立て)に限り許可
    - adapterからapplicationへの参照を許可
    - adapterからdomainへの参照を許可
    - applicationからdomainへの参照を許可
    - 上記以外の参照(domainからapplicationへの参照、applicationからadapterへの参照など)は許可しない
    - main.pyはすべてのレイヤーとcoreを参照してよい(構成ルート)
    - coreはどのレイヤーも参照しない。coreへの参照はmain.pyとadapter層(DB接続・設定の取得)に限り、views層・application層・domain層からは参照しない
  - **views**
    - 画面特化型API(BFF)として、フロントエンドの表示都合に合わせて複数のデータを結合・最適化したレスポンスを返す役割を担う
    - 画面専用のロジックはviewsレイヤー内に閉じ込め、1画面につき1つのViewControllerとし、複数画面で共有しない
    - controller, schema, mapperなどのコンポーネントを含む
      - **controller**: 画面単位のHTTPリクエストを処理し、application層のユースケースを呼び出して結果を結合すること。Repositoryやinfrastructureを直接呼び出さないこと
      - **schema**: 画面専用のリクエストやレスポンスのデータ構造をPydanticで定義する。adapterのschemaは参照せず、views内で定義すること
      - **mapper**: 画面専用のスキーマとDTOの相互変換を行う
    - 認証依存とユースケースの組み立ては、adapterのdependencyコンポーネントを利用する
  - **adapter**
    - WebAPIとしてHTTPリクエストを受け取り、内部のビジネスロジックであるapplication層に処理を委譲する役割を担う
    - controller, mapper, infrastructure, schema, dependency, exception handlerなどのコンポーネントを含む
      - **controller**: HTTPリクエストを処理し、application層のユースケースを呼び出すこと
      - **mapper**: HTTPリクエストやレスポンスのスキーマとDTOの相互変換を行う
      - **infrastructure**: DBアクセスや外部API呼び出しなど、永続化や通信に関する具体的な実装を行う。ORMモデル(SQLAlchemyモデル)はこのコンポーネント内に閉じ込め、ドメインモデルに詰め替えて返すこと
      - **schema**: HTTPリクエストやレスポンスのデータ構造(契約)をPydanticで定義する
      - **dependency**: FastAPIの依存性注入(`Depends`)で使う依存関数を定義する。認証依存、Session/Unit of Workの生成、infrastructureの実装をユースケースに注入して組み立てる処理をここに集約する。commit/rollbackはここでは行わない
      - **exception handler**: BusinessError・ApplicationErrorなどの例外をHTTPステータスコードとエラーレスポンスに変換する例外ハンドラを定義する。登録はmain.pyで行う
  - **application**
    - アダプター層からデータを受け取り、ドメイン層のビジネスロジックを呼び出す役割を担う
    - usecase, dto, converter, port, unit of work, exceptionなどのコンポーネントを含む
      - **usecase**: アプリケーションのユースケースを定義すること。Repositoryやportのインターフェースを通じてデータの取得・永続化・外部サービスの呼び出しを行うが、純粋なビジネスルールや判定ロジックはdomain層のserviceで定義すること。認可・存在チェック・楽観ロックの判定など、ユースケースの制御のための分岐は記述してよい。依存するUnit of Workやportはコンストラクタでインターフェースとして受け取り、RepositoryへはUnit of Work経由でアクセスする。具体的な実装をimportしないこと。1ユースケースは1つの業務目的とする
      - **dto**: データ転送オブジェクトを定義すること。ユースケースの入力はCommand、出力は結果DTOとして定義する
      - **converter**: ドメインモデルとDTOの相互変換を行う
      - **port**: 外部APIクライアントなど、ユースケースが利用する外部の仕組みのインターフェースを定義する。実装はadapter層のinfrastructureコンポーネントで行うこと。ドメインモデルの永続化はportではなくdomain層のrepositoryで扱う
      - **unit of work**: トランザクション境界のインターフェースを定義する。Repositoryへのアクセスを提供し、`async with`のコンテキストを正常に抜けた場合はcommit、例外が発生した場合はrollbackする。実装はadapter層のinfrastructureコンポーネントで行うこと
      - **exception**: ユースケース固有の業務例外(リソース未検出・権限不足・バージョン不一致など)と、アプリ例外(ApplicationError)を定義する。業務例外はdomain層のBusinessErrorを継承する
  - **domain**
    - ビジネス領域における純粋な業務ルールやデータ構造を定義する層で、アーキテクチャの中心となる。フレームワークやDB事情などに絶対に依存してはいけない(`fastapi`、`sqlalchemy`、`pydantic`などをimportしない)
    - model, repository, service, exceptionなどのコンポーネントを含む
      - **model**: ドメインモデル(エンティティ・値オブジェクト)を定義すること。DBのテーブル構造やフレームワークの事情などに絶対に依存しないこと
        - **エンティティ**: フィールドの変更は必ずエンティティのメソッドを経由し、メソッド内で不変条件(整合性)をチェックする
        - **値オブジェクト**: Email、Money、IDなど意味のあるプリミティブは値オブジェクトとして定義する
        - **集約**: 子エンティティの更新は集約ルートを経由して行う
        - **ファクトリメソッド**: 新規作成時の初期値や生成ロジックはファクトリメソッドに隠蔽する
        - **再構成メソッド**: DBから取得した値でドメインモデルを復元する場合は、ファクトリメソッドとは別の再構成用クラスメソッド(例: `reconstruct`)を用意し、infrastructureからはこれを使用する。再構成時は初期値の設定やIDの採番を行わない
        - **バージョン**: 楽観ロック用のversionはエンティティの属性として保持するが、ドメインロジックからは変更しない
      - **repository**: ドメインモデルの永続化を担当するが、インターフェースのみを定義し、実装はadapter層のinfrastructureコンポーネントで行うこと。引数や戻り値にはドメインモデルを使用すること
      - **service**: モデル単体では表現できない純粋なビジネスルールや判定ロジックを定義すること。DBアクセスや永続化の処理はapplication層のusecaseで行い、service内では行わないこと。内部状態を持たないステートレスな設計とする
      - **exception**: 業務例外の基底クラス(BusinessError)と、不変条件違反やビジネスルール違反を表すドメイン例外を定義する。HTTPステータスコードなどフレームワークの事情を持たせないこと
- タイムゾーン
  - アプリ内では常にUTCを使用すること
  - DBに保存する日時はUTCで保存すること
  - コンソールログやファイル名など、ユーザーが直接目にする日時は設定されたタイムゾーンで表示すること
- API設計
  - **画面特化API(BFF)**: `/views/{page-name}/{ids}`形式とし、ページ単位でAPIを設計する
  - **REST API**: `/{resource-name}/{ids}`形式とし、集約ルート単位でAPIを設計する
  - URLパスは`kebab-case`とする
  - パスにはバージョン番号を付与しない。破壊的変更が必要になった場合にのみ、新しいAPIのパスの先頭に`/v2/`のようなバージョンを付与し、既存のパスは維持する
  - HTTPメソッド・ステータスコードはREST規約に従う
  - 一覧取得APIはページングを行い、件数上限を設ける。ページング時はソート順を必ず指定する
- 認証・認可
  - 認証はFastAPIの依存性注入(`Depends`)でエンドポイントごとに付与する
  - 認可(ロール・所有権の検証)はユースケースの入り口で行い、Controllerのみに依存しない
- 楽観ロック
  - 更新系・削除系APIはversionヘッダーでリソースのバージョンを受け取り、DB上のバージョンと一致しない場合は409 Conflictを返す
  - ヘッダーの値は文字列で受け取るため、数値として扱う場合はキャストする
  - ユースケースで取得したエンティティのversionとCommandのversionを比較し、不一致の場合はapplication層の競合例外(BusinessErrorを継承)を送出する
  - 取得後の同時更新を検出するため、Repository実装の更新時に`WHERE version = ?`の条件を付ける。更新件数が0件の場合も同じ競合例外を送出する。versionのインクリメントはRepository実装で行う
- トランザクション
  - 1ユースケース = 1トランザクションとし、ユースケース内で`async with unit_of_work:`によりトランザクション境界を宣言する
  - commit/rollbackはUnit of Workのコンテキストに一任し、Repository実装やユースケース内で直接呼び出さない
  - commitはレスポンス送信前に完了させる。yield付き依存関数の終了処理でcommitするなど、レスポンス送信後にcommitされる構成にしない
  - 外部API呼び出しや通知などの副作用は、commitとの順序を考慮して配置する(コンテキストを抜けてcommitした後に実行する、またはアウトボックスを用いる)
  - Sessionはadapter層のdependencyでリクエストごとに生成し、リクエスト終了時にcloseする
- 例外処理
  - **Global Exception Filter**: FastAPIの例外ハンドラでアプリケーション全体で一貫した例外処理を実装すること
  - **業務例外(BusinessError)**: 業務ルール違反などクライアント起因のエラーとし、400系のステータスコードを返す
  - **アプリ例外(ApplicationError)**: システム障害など想定外のエラーとし、500系のステータスコードを返す
  - BusinessErrorの基底クラスは`contexts/shared/`に、ApplicationErrorは`application/exception/`に配置する
  - 例外からHTTPステータスコードへの変換はadapter層のexception handlerで一元的に行う
- 非同期処理
  - I/Oを伴う処理は`async def`で実装し、非同期対応のライブラリ(SQLAlchemyの`AsyncSession`、`httpx`など)を使用する
  - `async def`内で同期I/O(`requests`など)を呼び出さない
- ロギング
  - ログレベル(DEBUG/INFO/WARNING/ERROR)を用途に応じて使い分ける
  - すべてのログにリクエストID(相関ID)を出力し、後から追跡可能にする
  - パスワード、トークン、APIキーなどの機密情報をログや例外メッセージに出力しない
- 設定・シークレット
  - シークレットはハードコードせず、環境変数またはシークレットマネージャ経由で取得する
- データベース
  - DB依存の機能利用を禁止する。PostgreSQL固有の型・関数・構文(JSONB演算子、配列型など)を使わず、SQLAlchemyの標準的な構文で表現すること
  - DBのテーブル名・カラム名はスネークケースで命名すること
  - クエリはパラメータバインディングを使用し、文字列連結でSQLを組み立てない
  - スキーマ変更はAlembicのマイグレーションファイルで管理し、実装と同じPRに含める
- 命名規則
  - ファイル名は`snake_case`とし、コンポーネント識別をサフィックスで行うこと(`{役割}_{コンポーネント種別}.py`)
    - 例: `artist_controller.py`, `artist_service.py`, `artist_repository.py`
  - クラス名はファイル名をアッパーキャメルケースに変換したものとすること
    - 例: `ArtistController`, `ArtistService`, `ArtistRepository`
  - 関数名・変数名・引数名は`snake_case`とすること
  - 定数名は`UPPER_SNAKE_CASE`とすること
  - 型ヒントは関数の引数・戻り値に必ず付与すること

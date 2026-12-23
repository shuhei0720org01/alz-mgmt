# 15. CI/CDパイプライン構築 - 実践的な自動化 🚀

!!! info "この章で学ぶこと 📚"
    再利用可能ワークフローを使った実践的なCI/CDパイプラインを構築します：

    1. 再利用可能ワークフローの理解
    2. 環境設定とデプロイ戦略
    3. Plan/Apply自動化
    4. 本番運用のワークフロー設計

    この章を読めば、本格的なCI/CDパイプラインが作れます。

---

## CI/CDパイプラインの全体像 🗺️

GitHub ActionsによるTerraform CI/CDパイプラインの流れを視覚化してみましょう。

```mermaid
graph TB
    A[開発者: コード変更] --> B[feature ブランチにプッシュ]
    B --> C[Pull Request作成]
    
    C --> D[GitHub Actions: Plan ワークフロー]
    D --> D1[Checkout コード]
    D1 --> D2[fmt チェック / Validate]
    D2 --> D3[Terraform Init / Plan]
    D3 --> D4[Planの結果をPRにコメント]
    
    D4 --> E{レビュー承認?}
    E -->|承認| F[main ブランチにマージ]
    E -->|却下| G[修正して再プッシュ]
    G --> D
    
    F --> H[GitHub Actions: Apply ワークフロー]
    H --> H1[Checkout コード]
    H1 --> H2[Terraform Init]
    H2 --> H3[Terraform Plan 再確認]
    
    H3 --> I{Environment Protection<br/>承認待ち?}
    I -->|本番環境| J[承認者が手動承認]
    I -->|開発環境| K[承認スキップ]
    
    J --> L[Terraform Apply]
    K --> L
    
    L --> M[Azure: リソース作成/更新]
    M --> N[Slack/Teams: 通知（応用）]
    
    style A fill:#e1f5ff
    style D fill:#fff4e1
    style H fill:#ffe1e1
    style M fill:#e1ffe1
    style I fill:#ffebe1
```

**パイプラインの特徴**：

1. **PR時**: 自動でPlanを実行、変更内容を確認
2. **レビュー**: コードレビューと承認プロセス
3. **マージ時**: mainブランチへマージ後、自動でPlan → Apply
4. **承認制御**: 本番環境では、PlanとApplyの間で手動承認が必要
5. **通知（応用）**: デプロイ結果をSlack/Teamsに通知（このリポジトリには未実装。Part 4で実装例を紹介）

---

## Part 1: 再利用可能ワークフローの理解 🔄

### 再利用可能ワークフローとは ♻️

同じロジックを複数のワークフローで使い回す仕組みです。

![再利用可能ワークフローの仕組み](./img/diagrams/reusable-workflow.svg)

=== "通常のワークフロー（重複コード）"

    ```yaml title="ci.yaml（イメージ）"
    jobs:
      plan:
        steps:
          - uses: actions/checkout@v4
          - uses: hashicorp/setup-terraform@v3
          - uses: azure/login@v2
          - run: terraform init
          - run: terraform plan
    ```
    
    ```yaml title="cd.yaml（イメージ）"
    jobs:
      apply:
        steps:
          - uses: actions/checkout@v4
          - uses: hashicorp/setup-terraform@v3
          - uses: azure/login@v2
          - run: terraform init
          - run: terraform apply
    ```
    
    同じコードが2箇所に！

=== "再利用可能ワークフロー"

    ```yaml title="terraform-template.yaml（テンプレートのイメージ）"
    on:
      workflow_call:
        inputs:
          command:
            required: true
            type: string
    
    jobs:
      terraform:
        steps:
          - uses: actions/checkout@v4
          - uses: hashicorp/setup-terraform@v3
          - uses: azure/login@v2
          - run: terraform init
          - run: terraform ${{ inputs.command }}
    ```
    
    ```yaml title="ci.yaml（呼び出し側のイメージ）"
    jobs:
      plan:
        uses: org/repo/.github/workflows/terraform-template.yaml@main
        with:
          command: plan
    ```
    
    ```yaml title="cd.yaml（呼び出し側のイメージ）"
    jobs:
      apply:
        uses: org/repo/.github/workflows/terraform-template.yaml@main
        with:
          command: apply
    ```

!!! success "再利用可能ワークフローのメリット ✨"
    - コードの重複がなくなる
    - メンテナンスが楽
    - 一箇所直せば全体に反映
    - ベストプラクティスを標準化

---



### inputs/secrets の定義 🗝️

テンプレートに渡すパラメータを定義します。

=== "inputs（入力値）"

    ```yaml title="テンプレート側で定義（ci-template.yaml より）"
    on:
      workflow_call:
        inputs:
          root_module_folder_relative_path:
            description: 'Root Module Folder Relative Path'
            default: '.'
            type: string
          terraform_cli_version:
            description: 'Terraform CLI Version'
            default: 'latest'
            type: string
    ```
    
    ```yaml title="呼び出し側で指定（ci.yaml より）"
    jobs:
      validate_and_plan:
        uses: <あなたのgithub組織名>/alz-mgmt-templates/.github/workflows/ci-template.yaml@main
        # ...（name / permissions は省略）
        with:
          root_module_folder_relative_path: '.'
          terraform_cli_version: ${{ inputs.terraform_cli_version }}
    ```
    
    `with:` に書けるのは、テンプレート側が `inputs:` で定義した名前だけです。定義されていない名前を渡すと、ワークフローはエラーになって起動しません。

=== "secrets（機密情報）"

    ```yaml title="テンプレート側で定義（例）"
    on:
      workflow_call:
        secrets:
          SLACK_WEBHOOK_URL:
            required: true
    ```
    
    ```yaml title="呼び出し側で指定（例）"
    jobs:
      notify:
        uses: org/templates/.github/workflows/notify-template.yaml@main
        secrets:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
    ```

!!! tip "secrets: inherit と、このリポジトリの場合 💡"
    ```yaml
    jobs:
      notify:
        uses: org/templates/.github/workflows/notify-template.yaml@main
        secrets: inherit  # 呼び出し側のSecretsをまとめて渡す
    ```
    
    同じOrganization内のテンプレートなら、`secrets: inherit` と書くだけで呼び出し側のSecretsをまとめて渡せます。
    
    ちなみに、このリポジトリの `ci.yaml` / `cd.yaml` には `secrets:` がありません。OIDC認証なので、渡すべきSecretがそもそも無いからです。Client IDなどは、テンプレート側のジョブが `environment:` を指定して、Variables（`vars.*`）から直接読み取ります。

---

### outputs の活用 📤

テンプレートから値を返すことができます。このリポジトリのテンプレートは `outputs` を使っていませんが、仕組みとして知っておくと便利です。

```yaml title="テンプレート側の例（plan-template.yaml）"
on:
  workflow_call:
    outputs:
      plan_exitcode:
        description: 'Terraform plan exit code'
        value: ${{ jobs.plan.outputs.exitcode }}

jobs:
  plan:
    runs-on: ubuntu-latest
    outputs:
      exitcode: ${{ steps.plan.outputs.exitcode }}
    steps:
      # ...（checkout / setup-terraform（terraform_wrapper: false）/ init は省略）
      - id: plan
        run: |
          exitcode=0
          terraform plan -detailed-exitcode || exitcode=$?
          echo "exitcode=$exitcode" >> "$GITHUB_OUTPUT"
          # エラー（1）のときだけステップを失敗させる
          if [ "$exitcode" -eq 1 ]; then exit 1; fi
```

```yaml title="呼び出し側の例"
jobs:
  terraform_plan:
    uses: org/templates/.github/workflows/plan-template.yaml@main
  
  notify:
    needs: terraform_plan
    if: needs.terraform_plan.outputs.plan_exitcode == '2'
    runs-on: ubuntu-latest
    steps:
      - run: echo "Changes detected!"
```

**terraform plan -detailed-exitcode の exit code**:

- `0`: 変更なし
- `1`: エラー
- `2`: 変更あり

!!! warning "終了コードの受け取り方に注意 ⚠️"
    `run:` のシェルは、コマンドが0以外で終わるとその場でステップを失敗させます。`terraform plan -detailed-exitcode` の次の行で `$?` を見ようとしても、「変更あり（2）」の時点で止まってしまうので、`|| exitcode=$?` で受け取るのがポイントです。
    
    また、`hashicorp/setup-terraform` のラッパー（`terraform_wrapper`、既定で有効）を通すと終了コードの扱いが変わるので、この例では `terraform_wrapper: false` を前提にしています。

---

### 実際にコードを見てみよう 👀

#### テンプレートリポジトリの設計 🏗️

再利用可能ワークフローは、専用のテンプレートリポジトリに配置されています。
実際に見てみましょう。

- テンプレート：実践編で作成した「alz-mgmt-templates」リポジトリ
- 呼び出し側：実践編で作成した「alz-mgmt」リポジトリ

```text title="リポジトリ構成"
alz-mgmt-templates/
├── .github/
│   └── workflows/
│       ├── ci-template.yaml    ← 検証 + Plan用テンプレート
│       └── cd-template.yaml    ← Plan + Apply用テンプレート
└── README.md

alz-mgmt/
├── .github/
│   └── workflows/
│       ├── ci.yaml             ← テンプレートを呼び出す
│       └── cd.yaml             ← テンプレートを呼び出す
├── main.*.tf
├── variables.*.tf
└── ...（そのほかのTerraformコード）
```

**構成の理由**:

- **alz-mgmt-templates**: ワークフローのロジックを集約
- **alz-mgmt**: 実際のTerraformコード + テンプレート呼び出し

!!! tip "なぜ分けるの？ 💡"
    - 1つのテンプレートを複数プロジェクトで使い回せる
    - ワークフロー変更時、テンプレートだけ修正すればOK
    - プロジェクトコードとワークフローロジックを分離

---

#### コード解説 📝

じゃあ実際のコードはどうなっているのか順番に見ていきましょう。

##### 呼び出し側: CI ワークフロー 🏃‍♂️

まずは、alz-mgmtリポジトリのCIワークフローから。

```yaml title=".github/workflows/ci.yaml"
---
name: 01 Azure Landing Zones Continuous Integration
on:
  pull_request:
    branches:
      - main
  workflow_dispatch:
    inputs:
      terraform_cli_version:
        description: 'Terraform CLI Version'
        required: true
        default: 'latest'
        type: string

jobs:
  validate_and_plan:
    uses: <あなたのgithub組織名>/alz-mgmt-templates/.github/workflows/ci-template.yaml@main
    name: 'CI'
    permissions:
      id-token: write
      contents: read
      pull-requests: write
    with:
      root_module_folder_relative_path: '.'
      terraform_cli_version: ${{ inputs.terraform_cli_version }}
```

**コードの解説**:

#### トリガー設定 ⏰

```yaml
on:
  pull_request:
    branches:
      - main
  workflow_dispatch:
    inputs:
      terraform_cli_version:
        description: 'Terraform CLI Version'
        required: true
        default: 'latest'
        type: string
```

このワークフローは2つのタイミングで動きます：

1. **pull_request**: mainブランチへのPR作成・更新時

    - 誰かがfeatureブランチからPRを出すと自動実行（PRに追加でプッシュしたときも再実行）
    - Terraform Planで変更内容を確認

2. **workflow_dispatch**: 手動実行

    - GitHub Actionsの画面から手動でトリガー可能
    - Terraformのバージョンを指定できる（デフォルトは`latest`）

!!! tip "workflow_dispatchの使いどころ 💡"
    - PRを作らずにPlanだけ確認したい時
    - 特定のTerraformバージョンでテストしたい時
    - デバッグ目的で手動実行したい時

#### ジョブ定義 🛠️

```yaml
jobs:
  validate_and_plan:
    uses: <あなたのgithub組織名>/alz-mgmt-templates/.github/workflows/ci-template.yaml@main
    name: 'CI'
    permissions:
      id-token: write
      contents: read
      pull-requests: write
    with:
      root_module_folder_relative_path: '.'
      terraform_cli_version: ${{ inputs.terraform_cli_version }}
```

ここがポイント！実際の処理は`alz-mgmt-templates`リポジトリのテンプレートを呼び出しています。

**uses**: テンプレートの場所
```yaml
uses: <あなたのgithub組織名>/alz-mgmt-templates/.github/workflows/ci-template.yaml@main
```

- `<あなたのgithub組織名>/alz-mgmt-templates`: テンプレートのリポジトリ（`組織名/リポジトリ名`。筆者の環境では `shuhei0720org01/alz-mgmt-templates`）
- `.github/workflows/ci-template.yaml`: テンプレートファイルのパス
- `@main`: ブランチ指定（mainブランチの最新版を使用）

**permissions**: OIDCに必要な権限
```yaml
permissions:
  id-token: write      # OIDCトークンの発行
  contents: read       # コードの読み取り
  pull-requests: write # PRへのコメント書き込み
```

これがないとOIDCでAzureにログインできません。

**with**: テンプレートに渡すパラメータ
```yaml
with:
  root_module_folder_relative_path: '.'
  terraform_cli_version: ${{ inputs.terraform_cli_version }}
```

- `root_module_folder_relative_path`: Terraformコードの場所（ルートディレクトリ）
- `terraform_cli_version`: 使用するTerraformのバージョン

---

### 呼び出し側: CD ワークフロー

次に、CDワークフロー（デプロイ）を見てみましょう。

```yaml title=".github/workflows/cd.yaml"
---
name: 02 Azure Landing Zones Continuous Delivery
on:
  push:
    branches:
      - main
  workflow_dispatch:
    inputs:
      terraform_action:
        description: 'Terraform Action to perform'
        required: true
        default: 'apply'
        type: choice
        options:
          - 'apply'
          - 'destroy'
      terraform_cli_version:
        description: 'Terraform CLI Version'
        required: true
        default: 'latest'
        type: string

jobs:
  plan_and_apply:
    uses: <あなたのgithub組織名>/alz-mgmt-templates/.github/workflows/cd-template.yaml@main
    name: 'CD'
    permissions:
      id-token: write
      contents: read
    with:
      terraform_action: ${{ inputs.terraform_action }}
      root_module_folder_relative_path: '.'
      terraform_cli_version: ${{ inputs.terraform_cli_version }}
```

---

**コードの解説**:

#### トリガー設定

```yaml
on:
  push:
    branches:
      - main
  workflow_dispatch:
    inputs:
      terraform_action:
        description: 'Terraform Action to perform'
        required: true
        default: 'apply'
        type: choice
        options:
          - 'apply'
          - 'destroy'
      terraform_cli_version:
        description: 'Terraform CLI Version'
        required: true
        default: 'latest'
        type: string
```

CDワークフローも2つのタイミングで動きます：

1. **push**: mainブランチへのプッシュ時

    - PRがマージされたら自動実行
    - Terraform Plan → 承認 → Terraform Applyでリソースをデプロイ

2. **workflow_dispatch**: 手動実行

    - **terraform_action**: `apply`か`destroy`を選択
    - **terraform_cli_version**: Terraformバージョンを指定

!!! warning "destroyオプションについて ⚠️"
    `destroy`を選ぶと全リソースを削除します。本番環境では非常に危険なので、手動実行時のみ使えるようにしています。

#### ジョブ定義 🛠️

```yaml
jobs:
  plan_and_apply:
    uses: <あなたのgithub組織名>/alz-mgmt-templates/.github/workflows/cd-template.yaml@main
    name: 'CD'
    permissions:
      id-token: write
      contents: read
    with:
      terraform_action: ${{ inputs.terraform_action }}
      root_module_folder_relative_path: '.'
      terraform_cli_version: ${{ inputs.terraform_cli_version }}
```

**permissions**: CDではPRへのコメントが不要
```yaml
permissions:
  id-token: write      # OIDCトークンの発行
  contents: read       # コードの読み取り
  # pull-requests: write は不要
```

**with**: テンプレートに渡すパラメータ
```yaml
with:
  terraform_action: ${{ inputs.terraform_action }}  # apply or destroy
  root_module_folder_relative_path: '.'
  terraform_cli_version: ${{ inputs.terraform_cli_version }}
```

`inputs.*` に値が入るのは、手動実行（workflow_dispatch）のときだけです。mainへのpushで起動したときは空っぽのまま渡されますが、その場合テンプレート側は `apply` として動き、Terraformは最新版がインストールされます（理由はこのあとテンプレート側で解説します）。

---

### テンプレート側: CI テンプレート 🏗️

さて、ここからが本番です。実際の処理が書かれているテンプレート側のコードを見てみましょう。

```yaml title="alz-mgmt-templates/.github/workflows/ci-template.yaml"
---
name: Continuous Integration
on:
  workflow_call:
    inputs:
      root_module_folder_relative_path:
        description: 'Root Module Folder Relative Path'
        default: '.'
        type: string
      terraform_cli_version:
        description: 'Terraform CLI Version'
        default: 'latest'
        type: string

jobs:
  validate:
    name: Validate Terraform
    runs-on:
      ubuntu-latest
    environment: alz-mgmt-plan
    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Install Terraform
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_wrapper: false
          terraform_version: ${{ inputs.terraform_cli_version }}

      - name: Terraform Format Check
        run: |
          terraform \
          -chdir="${{inputs.root_module_folder_relative_path}}" \
          fmt \
          -check

      - name: Terraform Init
        run: |
          terraform \
          -chdir="${{inputs.root_module_folder_relative_path}}" \
          init \
          -backend=false

      - name: Terraform Validate
        run: |
          terraform \
          -chdir="${{inputs.root_module_folder_relative_path}}" \
          validate

  plan:
    name: Validate Terraform Plan
    needs: validate
    runs-on:
      ubuntu-latest
    concurrency: mgmt-tfstate
    environment: alz-mgmt-plan
    permissions:
      # NOTE: When modifying the token subject claims and adding `environment`.
      # If the `id-token` permission is granted at the workflow level
      # and the workflow has at least one job that does not specify an environment
      # then the action will fail with an internal error.
      id-token: write
      contents: read
      pull-requests: write
    env:
      ARM_CLIENT_ID: "${{ vars.AZURE_CLIENT_ID }}"
      ARM_SUBSCRIPTION_ID: "${{ vars.AZURE_SUBSCRIPTION_ID }}"
      ARM_TENANT_ID: "${{ vars.AZURE_TENANT_ID }}"
      ARM_USE_AZUREAD: true
      ARM_USE_OIDC: true
    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Install Terraform
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_wrapper: false
          terraform_version: ${{ inputs.terraform_cli_version }}

      - name: Terraform Init
        run: |
          terraform \
          -chdir="${{inputs.root_module_folder_relative_path}}" \
          init \
          -backend-config="resource_group_name=${{vars.BACKEND_AZURE_RESOURCE_GROUP_NAME}}" \
          -backend-config="storage_account_name=${{vars.BACKEND_AZURE_STORAGE_ACCOUNT_NAME}}" \
          -backend-config="container_name=${{vars.BACKEND_AZURE_STORAGE_ACCOUNT_CONTAINER_NAME}}" \
          -backend-config="key=terraform.tfstate"

      - name: Terraform Plan
        id: plan
        run: |
          terraform \
          -chdir="${{inputs.root_module_folder_relative_path}}" \
          plan \
          -input=false

      - name: Update Pull Request
        if: (success() || failure()) && github.event_name == 'pull_request'
        uses: actions/github-script@v6
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          script: |
            const output = `#### Terraform Plan 📖\`${{ steps.plan.outcome }}\`

            <details><summary>Run details</summary>

            The plan was a ${{ steps.plan.outcome }} see the action for more details.

            </details>

            *Pushed by: @${{ github.actor }}, Action: \`${{ github.event_name }}\`*`;

            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: output
            })
```

**コードの詳細解説**:

#### workflow_call定義 🏷️

```yaml
on:
  workflow_call:
    inputs:
      root_module_folder_relative_path:
        description: 'Root Module Folder Relative Path'
        default: '.'
        type: string
      terraform_cli_version:
        description: 'Terraform CLI Version'
        default: 'latest'
        type: string
```

これが「再利用可能ワークフロー」の印です。`workflow_call`を使うと、他のワークフローから呼び出せます。

受け取るパラメータは2つだけ。`ci.yaml` の `with:` で渡していた、あの2つです。

#### ジョブは2つ 🧩

```yaml
jobs:
  validate:
    name: Validate Terraform
    # ...（省略）

  plan:
    name: Validate Terraform Plan
    needs: validate
    # ...（省略）
```

- **validate**: コードの書式と文法をチェック（Azureには接続しない）
- **plan**: Azureに接続して `terraform plan` を実行

`needs: validate` があるので、validate が成功したときだけ plan に進みます。書式や文法が間違っているコードは、Azureに問い合わせる前に弾かれるわけです。

!!! info "4章のドリフト検出との関係 ℹ️"
    4章で作ったドリフト検出ワークフローが `Validate Terraform Plan` という名前のジョブを探していたのを覚えていますか？あれは、この plan ジョブの `name` です。

#### validate ジョブ: Checkout と Terraform のインストール 📦

```yaml
- name: Checkout Code
  uses: actions/checkout@v4

- name: Install Terraform
  uses: hashicorp/setup-terraform@v3
  with:
    terraform_wrapper: false
    terraform_version: ${{ inputs.terraform_cli_version }}
```

GitHubリポジトリのコードをチェックアウトして、Terraformをインストール。これがないと何もできません。

- `terraform_version`: 呼び出し側から渡されたバージョン。PRで起動したときは指定がないので、最新版がインストールされます
- `terraform_wrapper: false`: `setup-terraform` に付いてくるラッパースクリプトを使わず、`terraform` コマンドをそのまま実行する設定

#### validate ジョブ: 3つのチェック ✅

```yaml
- name: Terraform Format Check
  run: |
    terraform \
    -chdir="${{inputs.root_module_folder_relative_path}}" \
    fmt \
    -check

- name: Terraform Init
  run: |
    terraform \
    -chdir="${{inputs.root_module_folder_relative_path}}" \
    init \
    -backend=false

- name: Terraform Validate
  run: |
    terraform \
    -chdir="${{inputs.root_module_folder_relative_path}}" \
    validate
```

3つのステップを順番に実行します：

1. **`terraform fmt -check`**: コードのフォーマットチェック。整形されていないファイルがあるとエラーになり、ここでCIが止まります（実践編でプッシュ前に `terraform fmt` を実行していたのはこのため）
2. **`terraform init -backend=false`**: プロバイダーとモジュールのダウンロードだけ行う初期化。`-backend=false` でStateには接続しないので、Azureの認証はいりません
3. **`terraform validate`**: Terraformコードの文法チェック

`-chdir` は「このフォルダに移動してから実行する」というオプション。`root_module_folder_relative_path` は `.` なので、リポジトリのルートで実行されます。

#### plan ジョブ: 環境と認証 🔐

```yaml
plan:
  name: Validate Terraform Plan
  needs: validate
  runs-on:
    ubuntu-latest
  concurrency: mgmt-tfstate
  environment: alz-mgmt-plan
  permissions:
    # ...（コメントは省略）
    id-token: write
    contents: read
    pull-requests: write
  env:
    ARM_CLIENT_ID: "${{ vars.AZURE_CLIENT_ID }}"
    ARM_SUBSCRIPTION_ID: "${{ vars.AZURE_SUBSCRIPTION_ID }}"
    ARM_TENANT_ID: "${{ vars.AZURE_TENANT_ID }}"
    ARM_USE_AZUREAD: true
    ARM_USE_OIDC: true
```

- **concurrency**: 同じグループ名（`mgmt-tfstate`）のジョブは、同時に1つしか動きません。CDテンプレートのジョブも同じグループ名なので、同じStateに対するPlanやApplyが同時に走ってぶつかるのを防げます

- **environment**: GitHub Environmentsの`alz-mgmt-plan`を使用

    - この環境の `AZURE_CLIENT_ID`（Plan用のManaged Identity）が使われる
    - 読み取り中心の権限しか持たないManaged Identity

- **permissions**: OIDC + PRコメントに必要な権限

- **env**: TerraformがAzureに認証するための環境変数

    - `ARM_USE_OIDC: true`: OIDCで認証する
    - `ARM_CLIENT_ID` / `ARM_TENANT_ID` / `ARM_SUBSCRIPTION_ID`: どのIDで、どのテナント・サブスクリプションに接続するか
    - `ARM_USE_AZUREAD: true`: State用のAzure Storageにも、アクセスキーではなくAzure AD認証でアクセスする

`vars.*`はGitHubのVariablesに登録された値です（14章で見た、Bootstrapが登録してくれたもの）。

!!! tip "azure/login は使っていない 💡"
    14章の一般的な例では `azure/login` アクションでログインしていましたが、このテンプレートにそのステップはありません。Terraform自身が `ARM_*` 環境変数を見て、OIDCで認証します。

#### plan ジョブ: Terraform Init ⚙️

```yaml
- name: Terraform Init
  run: |
    terraform \
    -chdir="${{inputs.root_module_folder_relative_path}}" \
    init \
    -backend-config="resource_group_name=${{vars.BACKEND_AZURE_RESOURCE_GROUP_NAME}}" \
    -backend-config="storage_account_name=${{vars.BACKEND_AZURE_STORAGE_ACCOUNT_NAME}}" \
    -backend-config="container_name=${{vars.BACKEND_AZURE_STORAGE_ACCOUNT_CONTAINER_NAME}}" \
    -backend-config="key=terraform.tfstate"
```

今度はバックエンド（Azure Storage）に接続してTerraformを初期化します。

`terraform.tf` の `backend "azurerm" {}` は中身が空っぽでしたよね。その中身（リソースグループ名、ストレージアカウント名、コンテナー名、Stateのファイル名）を、ここで4つの `-backend-config` として渡しています。

#### plan ジョブ: Terraform Plan 📖

```yaml
- name: Terraform Plan
  id: plan
  run: |
    terraform \
    -chdir="${{inputs.root_module_folder_relative_path}}" \
    plan \
    -input=false
```

Plan実行。何が追加・変更・削除されるかは、このステップのログで確認できます。

- `-input=false`: 足りない変数があっても入力待ちにせず、エラーにする（CIには入力してくれる人がいないので）
- `id: plan`: 次のステップから `steps.plan.outcome` で成否を参照するための名前

#### plan ジョブ: PRへのコメント 💬

```yaml
- name: Update Pull Request
  if: (success() || failure()) && github.event_name == 'pull_request'
  uses: actions/github-script@v6
  with:
    github-token: ${{ secrets.GITHUB_TOKEN }}
    script: |
      const output = `#### Terraform Plan 📖\`${{ steps.plan.outcome }}\`

      <details><summary>Run details</summary>

      The plan was a ${{ steps.plan.outcome }} see the action for more details.

      </details>

      *Pushed by: @${{ github.actor }}, Action: \`${{ github.event_name }}\`*`;

      github.rest.issues.createComment({
        issue_number: context.issue.number,
        owner: context.repo.owner,
        repo: context.repo.repo,
        body: output
      })
```

これがPlanの結果をPRにコメントする部分！`github-script`を使ってGitHub APIを呼び出しています。

- **if**: 「Planが成功しても失敗しても」かつ「PRから起動されたとき」だけ実行。手動実行のときはコメント先のPRがないのでスキップされます
- **github-token**: `secrets.GITHUB_TOKEN` は、GitHubが実行のたびに自動で発行してくれるトークン。自分で登録するSecretではありません
- **コメントの内容**: Planの成否（`success` / `failure`）と、実行した人、イベント名

コメントに載るのは成否だけで、Planの中身そのものは載りません。詳しい内容はActionsのログを見に行く、という作りです。

Planが失敗したときは、Planのステップ自体がエラーで終わるので、ジョブ全体も失敗になります。

---

### テンプレート側: CD テンプレート 🏗️

最後に、CDテンプレート（Apply）を見てみましょう。

```yaml title="alz-mgmt-templates/.github/workflows/cd-template.yaml"
---
name: Continuous Delivery
on:
  workflow_call:
    inputs:
      terraform_action:
        description: 'Terraform Action to perform'
        default: 'apply'
        type: string
      root_module_folder_relative_path:
        description: 'Root Module Folder Relative Path'
        default: '.'
        type: string
      terraform_cli_version:
        description: 'Terraform CLI Version'
        default: 'latest'
        type: string

jobs:
  plan:
    name: Plan with Terraform
    runs-on:
      ubuntu-latest
    concurrency: mgmt-tfstate
    environment: alz-mgmt-plan
    permissions:
      id-token: write
      contents: read
    env:
      ARM_CLIENT_ID: "${{ vars.AZURE_CLIENT_ID }}"
      ARM_SUBSCRIPTION_ID: "${{ vars.AZURE_SUBSCRIPTION_ID }}"
      ARM_TENANT_ID: "${{ vars.AZURE_TENANT_ID }}"
      ARM_USE_AZUREAD: true
      ARM_USE_OIDC: true

    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Install Terraform
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_wrapper: false
          terraform_version: ${{ inputs.terraform_cli_version }}

      - name: Terraform Init
        run: |
          terraform \
          -chdir="${{inputs.root_module_folder_relative_path}}" \
          init \
          -backend-config="resource_group_name=${{vars.BACKEND_AZURE_RESOURCE_GROUP_NAME}}" \
          -backend-config="storage_account_name=${{vars.BACKEND_AZURE_STORAGE_ACCOUNT_NAME}}" \
          -backend-config="container_name=${{vars.BACKEND_AZURE_STORAGE_ACCOUNT_CONTAINER_NAME}}" \
          -backend-config="key=terraform.tfstate"

      - name: Terraform Plan for ${{ inputs.terraform_action == 'destroy' && 'Destroy' || 'Apply' }}
        run: |
          # shellcheck disable=SC2086
          terraform \
          -chdir="${{inputs.root_module_folder_relative_path}}" \
          plan \
          -out=tfplan \
          -input=false \
          ${{ inputs.terraform_action == 'destroy' && '-destroy' || '' }}

      - name: Create Module Artifact
        run: |
          $stagingDirectory = "staging"
          $rootModuleFolder = "${{inputs.root_module_folder_relative_path}}"
          New-Item -Path . -Name $stagingDirectory -ItemType "directory"
          Copy-Item -Path "./*" -Exclude @(".git", ".terraform", ".github",  $stagingDirectory) -Recurse -Destination "./$stagingDirectory"

          $rootModuleFolderTerraformFolder = Join-Path -Path "./$stagingDirectory" -ChildPath $rootModuleFolder -AdditionalChildPath ".terraform"
          if(Test-Path -Path $rootModuleFolderTerraformFolder) {
            Remove-Item -Path $rootModuleFolderTerraformFolder -Recurse -Force
          }

        shell: pwsh

      - name: Publish Module Artifact
        uses: actions/upload-artifact@v4
        with:
          name: module
          path: ./staging/

      - name: Show the Plan for Review
        run: |
          terraform \
          -chdir="${{inputs.root_module_folder_relative_path}}" \
          show \
          tfplan

  apply:
    needs: plan
    name: Apply with Terraform
    runs-on:
      ubuntu-latest
    concurrency: mgmt-tfstate
    environment: alz-mgmt-apply
    permissions:
      id-token: write
      contents: read
    env:
      ARM_CLIENT_ID: "${{ vars.AZURE_CLIENT_ID }}"
      ARM_SUBSCRIPTION_ID: "${{ vars.AZURE_SUBSCRIPTION_ID }}"
      ARM_TENANT_ID: "${{ vars.AZURE_TENANT_ID }}"
      ARM_USE_AZUREAD: true
      ARM_USE_OIDC: true
      AZAPI_RETRY_GET_AFTER_PUT_MAX_TIME: "60m" # Accounts for eventually consistent management group permissions propagation

    steps:
      - name: Download a Build Artifact
        uses: actions/download-artifact@v4
        with:
          name: module

      - name: Install Terraform
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_wrapper: false
          terraform_version: ${{ inputs.terraform_cli_version }}

      - name: Terraform Init
        run: |
          terraform \
          -chdir="${{inputs.root_module_folder_relative_path}}" \
          init \
          -backend-config="resource_group_name=${{vars.BACKEND_AZURE_RESOURCE_GROUP_NAME}}" \
          -backend-config="storage_account_name=${{vars.BACKEND_AZURE_STORAGE_ACCOUNT_NAME}}" \
          -backend-config="container_name=${{vars.BACKEND_AZURE_STORAGE_ACCOUNT_CONTAINER_NAME}}" \
          -backend-config="key=terraform.tfstate"

      - name: Terraform ${{ inputs.terraform_action == 'destroy' && 'Destroy' || 'Apply' }}
        run: |
          terraform \
          -chdir="${{inputs.root_module_folder_relative_path}}" \
          apply \
          -input=false \
          -auto-approve \
          tfplan
```

**コードの詳細解説**:

#### workflow_call定義 🏷️

```yaml
on:
  workflow_call:
    inputs:
      terraform_action:
        description: 'Terraform Action to perform'
        default: 'apply'
        type: string
```

CI テンプレートとの違いは`terraform_action`パラメータ。`apply`か`destroy`を受け取ります。

#### ジョブは2つ、環境も2つ 🔐

```yaml
jobs:
  plan:
    name: Plan with Terraform
    # ...（省略）
    environment: alz-mgmt-plan
    # ...（省略）

  apply:
    needs: plan
    name: Apply with Terraform
    # ...（省略）
    environment: alz-mgmt-apply
    # ...（省略）
```

- **plan ジョブ**: `alz-mgmt-plan`環境を使用

    - 読み取り中心のManaged Identity
    - 承認ルールがないので、すぐに実行される

- **apply ジョブ**: `alz-mgmt-apply`環境を使用

    - 書き込み可能なManaged Identity
    - 承認ルールが設定されている（Required reviewers）

- **permissions**: どちらのジョブもPRコメント不要なので`pull-requests: write`なし

ここが大事なポイント！承認ルールは `alz-mgmt-apply` 環境に付いているので、 **plan ジョブが終わったあと、apply ジョブが始まる手前** で承認待ちになります。3章のハンズオンで「terraform planが終わって承認待ちになる」のを見ましたよね。あれです。

#### plan ジョブ: Planを作って保存 📖

Checkout → Terraformのインストール → Init までは、CIテンプレートの plan ジョブと同じです。違うのはここから。

```yaml
- name: Terraform Plan for ${{ inputs.terraform_action == 'destroy' && 'Destroy' || 'Apply' }}
  run: |
    # shellcheck disable=SC2086
    terraform \
    -chdir="${{inputs.root_module_folder_relative_path}}" \
    plan \
    -out=tfplan \
    -input=false \
    ${{ inputs.terraform_action == 'destroy' && '-destroy' || '' }}
```

- `-out=tfplan`: Planの結果を `tfplan` というファイルに保存する
- `${{ inputs.terraform_action == 'destroy' && '-destroy' || '' }}`: `terraform_action` が `destroy` のときだけ `-destroy` オプションを付ける

`A && B || C` は、GitHub Actionsの式で「AならB、そうでなければC」を表す書き方です。

!!! info "mainへのpushで起動したときは？ ℹ️"
    `terraform_action` に `apply` / `destroy` が入るのは、手動実行（workflow_dispatch）で選んだときだけ。PRのマージ（push）で起動したときは空っぽです。
    
    空っぽは `destroy` ではないので、`-destroy` は付きません。つまり **pushのときは必ずapply** として動きます。`destroy` になるのは、手動実行で明示的に選んだときだけです。

#### plan ジョブ: コードとPlanをArtifactに保存 📦

```yaml
- name: Create Module Artifact
  run: |
    $stagingDirectory = "staging"
    $rootModuleFolder = "${{inputs.root_module_folder_relative_path}}"
    New-Item -Path . -Name $stagingDirectory -ItemType "directory"
    Copy-Item -Path "./*" -Exclude @(".git", ".terraform", ".github",  $stagingDirectory) -Recurse -Destination "./$stagingDirectory"
    # ...（コピー先に残った .terraform フォルダを削除する処理は省略）

  shell: pwsh

- name: Publish Module Artifact
  uses: actions/upload-artifact@v4
  with:
    name: module
    path: ./staging/

- name: Show the Plan for Review
  run: |
    terraform \
    -chdir="${{inputs.root_module_folder_relative_path}}" \
    show \
    tfplan
```

- **Create Module Artifact**: Terraformコード一式と、さっき保存した `tfplan` を `staging` フォルダにコピー（`.git`、`.terraform`、`.github` は除く）。`shell: pwsh` なので、ここだけPowerShellで書かれています
- **Publish Module Artifact**: `staging` フォルダを `module` という名前のArtifactとしてアップロード
- **Show the Plan for Review**: 保存したPlanを、人が読める形でログに表示

承認者は、この「Show the Plan for Review」のログで変更内容を確認してから承認します。

#### apply ジョブ: 保存したPlanを適用 🚀

```yaml
- name: Download a Build Artifact
  uses: actions/download-artifact@v4
  with:
    name: module

# ...（Install Terraform / Terraform Init は plan ジョブと同じなので省略）

- name: Terraform ${{ inputs.terraform_action == 'destroy' && 'Destroy' || 'Apply' }}
  run: |
    terraform \
    -chdir="${{inputs.root_module_folder_relative_path}}" \
    apply \
    -input=false \
    -auto-approve \
    tfplan
```

承認されると apply ジョブが動きます：

1. plan ジョブがアップロードした `module` Artifact（コード + `tfplan`）をダウンロード。Checkoutはしません
2. Terraformをインストールして、もう一度Init（`.terraform` フォルダはArtifactに入れていないため）
3. `terraform apply ... tfplan` で、**保存しておいたPlanをそのまま適用**

承認者が確認したPlanと、実際に適用される内容が必ず一致する。これがこの作りのいいところです。

`destroy` のときも同じステップが動きます。`-destroy` 付きで作った `tfplan` を適用すれば削除になるので、Destroy専用のステップはありません。

apply ジョブには、環境変数がもう1つ追加されています：

```yaml
AZAPI_RETRY_GET_AFTER_PUT_MAX_TIME: "60m" # Accounts for eventually consistent management group permissions propagation
```

管理グループの権限は反映に時間がかかることがあるので、azapiプロバイダーがリソース作成直後の読み取りに失敗しても、最大60分までリトライするための設定です。

!!! tip "なぜ2回Planを実行？ 💡"
    - 1回目（CI）: PRレビュー時
    - 2回目（CD）: Apply直前の最終確認
    
    マージ後に他の変更が入っている可能性があるため、Apply前にもう一度Planします。実際に適用されるのは、この2回目のPlan（`tfplan`）です。

!!! danger "Destroy は慎重に ❗"
    手動実行（workflow_dispatch）でのみ使用できるようにしています。本番環境では絶対に使わないでください。

---

### コード全体の流れ 🔄

これで全体像がわかりましたね。最後に流れを整理しましょう。

```mermaid
graph LR
    A[開発者] -->|1. PR作成| B[ci.yaml]
    B -->|2. 呼び出し| C[ci-template.yaml]
    C -->|3. Plan実行| D[PRにコメント]
    
    E[レビュアー] -->|4. 承認| F[mainにマージ]
    F -->|5. 自動実行| G[cd.yaml]
    G -->|6. 呼び出し| H[cd-template.yaml]
    H -->|7. Plan後に承認待ち| I[承認者]
    I -->|8. 承認| J[Apply実行]
    
    style C fill:#fff4e1
    style H fill:#ffe1e1
```

**各ファイルの役割**:

| ファイル | 役割 | 配置場所 |
|---------|------|---------|
| `ci.yaml` | PR時のトリガー | alz-mgmt |
| `cd.yaml` | mainマージ時のトリガー | alz-mgmt |
| `ci-template.yaml` | 検証 + Plan処理のロジック | alz-mgmt-templates |
| `cd-template.yaml` | Plan + Apply処理のロジック | alz-mgmt-templates |

**再利用可能ワークフローのメリットが実感できましたか？**

- alz-mgmtのワークフローはシンプル（20〜30行程度）
- 複雑なロジックはテンプレート側に集約（100行以上）
- 他のプロジェクトでもテンプレートを再利用可能
- テンプレート修正で全プロジェクトに反映

これが「DRY（Don't Repeat Yourself）」原則ってやつです！

---

## Part 2: 環境設定とデプロイ戦略 🏞️

### Environments の作成 🏗️

GitHub EnvironmentsでPlan環境とApply環境を分けます。どちらも2章のBootstrapが自動で作ってくれているので、中身を確認してみましょう（自分で作る場合は Settings → Environments → New environment）。

=== "Plan環境"

    **場所**: Settings → Environments → `alz-mgmt-plan`
    
    **名前**: `alz-mgmt-plan`
    
    **Protection rules**:
    
    - Required reviewers: なし（自動実行）
    - Deployment branches: 制限なし（PRのブランチからもPlanを実行するため）
    
    **Environment Variables**:
    
    ```
    AZURE_CLIENT_ID: <id-alz-mgmt-japaneast-plan-001 のClient ID>
    ```

=== "Apply環境"

    **場所**: Settings → Environments → `alz-mgmt-apply`
    
    **名前**: `alz-mgmt-apply`
    
    **Protection rules**:
    
    - Required reviewers: ✅ 承認者チーム `alz-mgmt-approvers`（Bootstrapの `apply_approvers` に指定したユーザー）
    - Wait timer: なし
    - Deployment branches: `Protected branches only`（保護ルールが付いたブランチ = `main` のみ）
    
    **Environment Variables**:
    
    ```
    AZURE_CLIENT_ID: <id-alz-mgmt-japaneast-apply-001 のClient ID>
    ```

=== "リポジトリ共通"

    **場所**: Settings → Secrets and variables → Actions → Variables
    
    **Repository Variables**（Plan / Apply の両方で使う値）:
    
    ```
    AZURE_TENANT_ID: <tenant-id>
    AZURE_SUBSCRIPTION_ID: <subscription-id>
    BACKEND_AZURE_RESOURCE_GROUP_NAME: rg-alz-mgmt-state-japaneast-001
    BACKEND_AZURE_STORAGE_ACCOUNT_NAME: stoalzmgmjap001xxxx
    BACKEND_AZURE_STORAGE_ACCOUNT_CONTAINER_NAME: mgmt-tfstate
    ```

!!! success "環境分離のメリット ✨"
    - Plan用とApply用でManaged Identityを分ける（最小権限）
    - Apply環境は承認必須（誤デプロイ防止）
    - 環境ごとに異なる設定が可能

---

### Protection rules の設定 🛡️

Apply環境には必ず承認ルールを設定しましょう。Bootstrapが設定してくれた内容はこうなっています。

```yaml title="Settings → Environments → alz-mgmt-apply → Protection rules"
✅ Required reviewers
   Reviewers:
     👥 alz-mgmt-approvers（承認者チーム）
   
   ※ チームのメンバーのいずれか1人の承認で実行可能

⏱ Wait timer
   なし（承認されたらすぐ実行）

🌿 Deployment branches
   Protected branches only:
     ✓ main（ブランチ保護ルールが付いているブランチ）
```

**ワークフローでの動作**:

```yaml title="alz-mgmt-templates/.github/workflows/cd-template.yaml（applyジョブを抜粋）"
jobs:
  # ...（plan ジョブは省略）

  apply:
    needs: plan
    name: Apply with Terraform
    runs-on:
      ubuntu-latest
    concurrency: mgmt-tfstate
    environment: alz-mgmt-apply
    # ...（以下省略）
```

plan ジョブが終わってこのジョブの番になると、指定された承認者にGitHubから通知が来て、承認するまで待機します。

---

### Plan環境とApply環境 ⚖️

2つの環境の違いを理解しましょう。

=== "Plan環境（検証用）"

    **目的**: PRレビュー時の検証
    
    **権限**: 読み取り中心（カスタムロール「Azure Landing Zones Management Group Reader」「Azure Landing Zones Subscription Reader」）
    
    **承認**: 不要（自動実行）
    
    **トリガー**: PR作成・更新時（CI）。mainへのPush後のPlan（CD）でも使用
    
    ```yaml title="使用例（イメージ）"
    on:
      pull_request:
        branches: [main]
    
    jobs:
      plan:
        environment: alz-mgmt-plan
        steps:
          - run: terraform plan
    ```

=== "Apply環境（本番適用）"

    **目的**: mainマージ後のデプロイ
    
    **権限**: 書き込み可能（カスタムロール「Azure Landing Zones Management Group Contributor」「Azure Landing Zones Subscription Owner」）
    
    **承認**: 必要（承認者の承認後実行）
    
    **トリガー**: mainへのPush（Planのあと）
    
    ```yaml title="使用例（イメージ）"
    on:
      push:
        branches: [main]
    
    jobs:
      apply:
        environment: alz-mgmt-apply
        steps:
          - run: terraform apply -auto-approve
    ```

!!! warning "絶対に守るルール ⚠️"
    - Plan環境に書き込み権限を与えない
    - Apply環境には必ず承認ルールを設定
    - mainブランチ保護ルールも併用

---

### Approval設定 ✅

承認フローの詳細を見てみましょう。

```mermaid
sequenceDiagram
    participant Dev as 開発者
    participant GH as GitHub Actions
    participant Approver as 承認者
    participant Azure as Azure
    
    Dev->>GH: mainにPush
    GH->>GH: Plan Job実行（環境: alz-mgmt-plan）
    GH->>GH: Apply Job待機（環境: alz-mgmt-apply）
    GH->>Approver: 承認リクエスト通知
    Approver->>Approver: Planを確認
    Approver->>GH: 承認 or 拒否
    alt 承認
        GH->>Azure: Terraform Apply実行
        Azure->>GH: デプロイ完了
    else 拒否
        GH->>GH: ジョブキャンセル
    end
```

**承認画面**:

GitHub Actions実行画面で、承認待ちの表示が出ます：

```text
⏸ Waiting for approval
   
   This workflow is waiting for approval from:
   - user1@example.com
   - user2@example.com
   
   [Review deployments]
```

承認者は「Review deployments」をクリックして承認・拒否を選択します。

---

### デプロイ戦略の選択 🎯

プロジェクトに応じたデプロイ戦略を選びましょう。

=== "戦略1: 完全自動化"

    **特徴**: mainマージ後、自動でデプロイ
    
    **適用**: 開発初期、検証環境
    
    ```yaml title="cd.yaml（イメージ）"
    on:
      push:
        branches: [main]
    
    jobs:
      apply:
        environment: alz-mgmt-apply
        # Protection rulesなし
        steps:
          - run: terraform apply -auto-approve
    ```

=== "戦略2: 承認後自動デプロイ"

    **特徴**: 承認後、自動でデプロイ
    
    **適用**: 本番環境（推奨）
    
    ```yaml title="cd.yaml（イメージ）"
    on:
      push:
        branches: [main]
    
    jobs:
      apply:
        environment: alz-mgmt-apply
        # Protection rules: Required reviewers
        steps:
          - run: terraform apply -auto-approve
    ```

=== "戦略3: 手動トリガー"

    **特徴**: 手動実行のみ
    
    **適用**: 重要な変更時のみデプロイ
    
    ```yaml title="cd.yaml（イメージ）"
    on:
      workflow_dispatch:
        inputs:
          confirm:
            description: 'Type "DEPLOY" to confirm'
            required: true
    
    jobs:
      apply:
        if: inputs.confirm == 'DEPLOY'
        environment: alz-mgmt-apply
        steps:
          - run: terraform apply -auto-approve
    ```

!!! tip "推奨: 戦略2（承認後自動デプロイ） 💡"
    - 誤デプロイを防げる
    - Planを確認してから承認
    - 承認後は自動化（手間なし）
    - このリポジトリ（Bootstrapが作る構成）もこの方式

---

## Part 3: Plan/Apply自動化 🤖

### Terraform Plan ワークフロー 📝

PR作成時に自動でPlanを実行します。

```yaml title=".github/workflows/ci.yaml（抜粋）"
name: 01 Azure Landing Zones Continuous Integration
on:
  pull_request:
    branches:
      - main
  # ...（workflow_dispatch は省略）

jobs:
  validate_and_plan:
    uses: <あなたのgithub組織名>/alz-mgmt-templates/.github/workflows/ci-template.yaml@main
    name: 'CI'
    # ...（permissions は省略）
    with:
      root_module_folder_relative_path: '.'
      terraform_cli_version: ${{ inputs.terraform_cli_version }}
```

**動作**:

1. PR作成（またはPRへの追加プッシュ）
2. GitHub Actions起動
3. ci-template.yaml呼び出し
4. validate ジョブ: フォーマットチェックと文法チェック
5. plan ジョブ: Terraform Plan実行
6. Planの成否をPRにコメント

---

### Terraform Apply ワークフロー 🚀

mainマージ後に自動でPlan → Applyを実行します。

```yaml title=".github/workflows/cd.yaml（抜粋）"
name: 02 Azure Landing Zones Continuous Delivery
on:
  push:
    branches:
      - main
  # ...（workflow_dispatch は省略）

jobs:
  plan_and_apply:
    uses: <あなたのgithub組織名>/alz-mgmt-templates/.github/workflows/cd-template.yaml@main
    name: 'CD'
    # ...（permissions は省略）
    with:
      terraform_action: ${{ inputs.terraform_action }}
      root_module_folder_relative_path: '.'
      terraform_cli_version: ${{ inputs.terraform_cli_version }}
```

**動作**:

1. mainにPush（PRのマージ）
2. GitHub Actions起動、cd-template.yaml呼び出し
3. plan ジョブ: Terraform Plan実行（`tfplan` を保存）
4. apply ジョブの手前で承認待ち
5. 承認後、Terraform Apply実行（保存した `tfplan` を適用）

---

### PR時の自動Plan 💬

PRにPlanの結果をコメントする実装です。

```yaml title="ci-template.yaml（planジョブのstepsを抜粋）"
      - name: Terraform Plan
        id: plan
        run: |
          terraform \
          -chdir="${{inputs.root_module_folder_relative_path}}" \
          plan \
          -input=false

      - name: Update Pull Request
        if: (success() || failure()) && github.event_name == 'pull_request'
        uses: actions/github-script@v6
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          script: |
            // ...（コメント本文を組み立てて github.rest.issues.createComment で投稿。Part 1参照）
```

PRには、こんなコメントが付きます：

```text title="PRに付くコメントのイメージ"
Terraform Plan 📖 success

▶ Run details

Pushed by: @your-name, Action: pull_request
```

Planの中身そのものはコメントには載りません。PRのChecksやActionsタブから「Validate Terraform Plan」ジョブのログを開いて確認します。


!!! warning "auto-approveの注意 ⚠️"
    `terraform apply -auto-approve` は承認プロンプトをスキップします。
    
    - 承認はGitHub Environmentsで行う
    - Terraformでは自動実行

---

### エラーハンドリング 🚨

エラー発生時に通知する応用例です（このリポジトリのテンプレートには未実装）。

```yaml title="エラー通知の実装例（応用）"
jobs:
  terraform_apply:
    permissions:
      id-token: write
      contents: read
      statuses: write  # コミットステータスの書き込みに必要
    steps:
      - name: Terraform Apply
        id: apply
        run: terraform apply -auto-approve
        continue-on-error: true
      
      - name: Notify on failure
        if: steps.apply.outcome == 'failure'
        uses: actions/github-script@v7
        with:
          script: |
            github.rest.repos.createCommitStatus({
              owner: context.repo.owner,
              repo: context.repo.repo,
              sha: context.sha,
              state: 'failure',
              context: 'Terraform Apply',
              description: 'Apply failed! Check logs.'
            });
      
      - name: Fail job if apply failed
        if: steps.apply.outcome == 'failure'
        run: exit 1
```

!!! tip "Slack通知も追加可能 💡"
    ```yaml
    - name: Notify Slack
      if: failure()
      uses: slackapi/slack-github-action@v1
      with:
        payload: |
          {
            "text": "Terraform Apply failed in ${{ github.repository }}"
          }
      env:
        SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
        SLACK_WEBHOOK_TYPE: INCOMING_WEBHOOK
    ```

---

## Part 4: 本番運用のワークフロー設計 🏢

### ブランチ戦略 🌳

実践編（2〜4章）とこのリポジトリのワークフローは、`feature/*` → `main` だけのシンプルな構成です。ここでは、チーム開発が本格化したときの発展形として、`develop` ブランチを挟むGit Flowベースのブランチ戦略を紹介します。

```mermaid
gitGraph
    commit id: "Initial"
    branch develop
    checkout develop
    commit id: "Dev work"
    branch feature/add-vnet
    checkout feature/add-vnet
    commit id: "Add VNet"
    commit id: "Fix config"
    checkout develop
    merge feature/add-vnet
    checkout main
    merge develop tag: "v1.0.0"
```

**ブランチ構成**:

- **main**: 本番環境（保護ブランチ）
- **develop**: 開発環境
- **feature/***: 機能開発ブランチ

**ワークフロートリガー**:

```yaml title="ブランチ別トリガー（developブランチを追加する場合の例）"
# ci.yaml 側: main と develop 向けのPRで実行
on:
  pull_request:
    branches:
      - main
      - develop

# cd.yaml 側: mainへのpushのみ
on:
  push:
    branches:
      - main
```

---

### レビュー承認フロー ✅

PRレビュー → 承認 → マージ → 自動デプロイの流れです。

```mermaid
sequenceDiagram
    participant Dev as 開発者
    participant PR as Pull Request
    participant Reviewer as レビュアー
    participant CI as GitHub Actions (CI)
    participant Main as main branch
    participant CD as GitHub Actions (CD)
    
    Dev->>PR: feature → main PR作成
    PR->>CI: CI起動（Terraform Plan）
    CI->>PR: Plan結果をコメント
    Reviewer->>PR: Plan確認
    Reviewer->>PR: コードレビュー
    Reviewer->>PR: Approve
    Dev->>Main: マージ
    Main->>CD: CD起動（Terraform Plan）
    CD->>CD: 承認待ち
    Reviewer->>CD: Apply承認
    CD->>CD: デプロイ実行（Terraform Apply）
```

**各ステップの詳細**:

1. **PR作成**: feature → main
2. **CI実行**: Terraform Plan
3. **Plan確認**: レビュアーがPlanを確認
4. **コードレビュー**: 変更内容を確認
5. **Approve**: レビュー承認
6. **マージ**: mainブランチへ統合
7. **CD実行**: Terraform Plan（Applyの手前で承認待ち）
8. **Apply承認**: Planを確認してデプロイを承認
9. **デプロイ実行**: Terraform Applyでリソース作成

---

### mainブランチ保護ルール 🛡️

mainブランチには必ず保護ルールを設定します。基本のルールはBootstrapが設定してくれていますが、本番運用では次のような設定がおすすめです。

```yaml title="Settings → Branches → Branch protection rules"
Branch name pattern: main

✅ Require a pull request before merging
   ✅ Require approvals: 1
   ✅ Dismiss stale pull request approvals when new commits are pushed

✅ Require status checks to pass before merging
   ✅ Require branches to be up to date before merging
   Status checks:
     ✓ CI / Validate Terraform Plan

✅ Require conversation resolution before merging

✅ Do not allow bypassing the above settings
   Include administrators: ✅

❌ Allow force pushes
❌ Allow deletions
```

Status checksに指定する名前は、再利用可能ワークフローの場合「呼び出し側のジョブ名 / テンプレート側のジョブ名」の形になります。このリポジトリのPlanなら `CI / Validate Terraform Plan` です。

!!! danger "絶対に設定すべきルール ❗"
    - PR必須（直接Pushを禁止）
    - 承認必須（最低1人）
    - Status check必須（Plan成功が条件）
    - 管理者も例外なし

!!! info "Bootstrapが設定してくれているルール ℹ️"
    2章のBootstrapは、mainブランチに次の保護ルールを自動で設定しています：
    
    - PR必須（新しいコミットがプッシュされたら古い承認は取り消し）
    - 会話（レビューコメント）の解決必須
    - 直線的な履歴のみ（マージコミット禁止）
    - 管理者にも適用
    
    PRの承認必須人数は、Bootstrapの `apply_approvers` に2人以上指定していれば1人、1人だけなら0人になります（自分のPRは自分で承認できないので、1人でもマージできるようにするため）。Status checkの必須化は自動では設定されないので、必要に応じて追加しましょう。

---

### エラーハンドリング 🚨

本番運用で検討したいエラーハンドリングの応用例です（このリポジトリのテンプレートには未実装）。

=== "リトライ機能"

    ```yaml title="一時的なエラーのリトライ"
    steps:
      - name: Terraform Init with retry
        uses: nick-fields/retry@v2
        with:
          timeout_minutes: 10
          max_attempts: 3
          retry_wait_seconds: 30
          command: terraform init
    ```

=== "タイムアウト設定"

    ```yaml title="長時間実行の防止"
    jobs:
      terraform_apply:
        timeout-minutes: 60  # 1時間でタイムアウト
        steps:
          - run: terraform apply -auto-approve
    ```

=== "ロールバック準備"

    Stateのバックアップは、ワークフローで取らなくても大丈夫です。Bootstrapが作るState用ストレージアカウントは、既定でBlobの「バージョン管理」と「論理的な削除（7日間）」が有効になっているので、`terraform.tfstate` が書き換わるたびに前のバージョンが自動で残ります。
    
    ```text title="確認する場所（Azure Portal）"
    State用ストレージアカウント（stoalzmgmjap001xxxx）
      ├── データ保護 → Blobのバージョン管理 / 論理的な削除が有効になっているか
      └── コンテナー → mgmt-tfstate → terraform.tfstate → バージョン
    ```
    
    !!! warning "StateをArtifactに保存しない ⚠️"
        `terraform state pull` で取り出したStateを、GitHubのArtifactにアップロードしてバックアップする方法は避けましょう。Stateにはリソースの詳細情報（場合によっては秘密情報）が含まれていて、Artifactはリポジトリを読める人なら誰でもダウンロードできてしまいます。

---

### ロールバック戦略 🔙

デプロイ失敗時のロールバック方法です。

=== "方法1: Git Revert"

    ```bash title="前のコミットに戻す"
    # mainは保護されていて直接プッシュできないので、Revert用のブランチを作る
    git checkout main && git pull
    git checkout -b revert/last-change
    
    # 最新のコミットを取り消す
    git revert --no-edit HEAD
    git push origin revert/last-change
    
    # PR作成 → CIでPlanを確認 → マージ
    # CDワークフローが自動実行され、前の状態にロールバック
    ```
    
    マージ済みPRの画面にある「Revert」ボタンでも、同じ内容のPRを作れます。

=== "方法2: Stateの復元（最終手段）"

    Stateファイル自体が壊れてしまったときの最終手段です。ワークフローで自動化せず、手作業で慎重に行います。
    
    1. 実行中のCI/CDワークフローがないことを確認する
    2. Azure PortalでState用ストレージアカウントのコンテナー `mgmt-tfstate` を開き、`terraform.tfstate` の「バージョン」から、戻したい時点のバージョンを現在のバージョンに戻す
    3. CIワークフローを手動実行（workflow_dispatch）して、Planの差分が想定どおりか確認する
    
    このストレージアカウントはアクセスキーが無効なので、Blobを操作するには自分のユーザーに「ストレージ BLOB データ共同作成者」などのデータ用ロールが必要です。
    
    !!! warning "Stateを戻してもAzureのリソースは戻らない ⚠️"
        Stateは「Terraformが管理しているリソースの記録」でしかありません。古いStateに戻しても、Azure上のリソースは変わりません。デプロイした内容を元に戻したいときは、方法1（Git Revert）を使いましょう。

=== "方法3: タグベースデプロイ"

    ```yaml title="特定バージョンをデプロイ（イメージ）"
    on:
      push:
        tags:
          - 'v*'
    
    jobs:
      deploy:
        steps:
          - uses: actions/checkout@v4
            with:
              ref: ${{ github.ref }}
          
          - name: Deploy specific version
            run: terraform apply -auto-approve
    ```

!!! tip "推奨: 方法1（Git Revert） 💡"
    - 一番シンプル
    - 履歴が残る
    - 再現可能

---

### 通知設定 🔔

デプロイ成功・失敗を通知する応用例です（このリポジトリには未実装）。

=== "Slack通知"

    ```yaml title="Slack通知の実装"
    steps:
      - name: Notify Success
        if: success()
        uses: slackapi/slack-github-action@v1
        with:
          payload: |
            {
              "text": "✅ Deployment succeeded",
              "blocks": [
                {
                  "type": "section",
                  "text": {
                    "type": "mrkdwn",
                    "text": "*Deployment Successful* ✅\n\nRepository: ${{ github.repository }}\nBranch: ${{ github.ref }}\nCommit: ${{ github.sha }}"
                  }
                }
              ]
            }
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
          SLACK_WEBHOOK_TYPE: INCOMING_WEBHOOK
      
      - name: Notify Failure
        if: failure()
        uses: slackapi/slack-github-action@v1
        with:
          payload: |
            {
              "text": "❌ Deployment failed",
              "blocks": [
                {
                  "type": "section",
                  "text": {
                    "type": "mrkdwn",
                    "text": "*Deployment Failed* ❌\n\nRepository: ${{ github.repository }}\nBranch: ${{ github.ref }}\nCommit: ${{ github.sha }}\n\n<${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}|View Logs>"
                  }
                }
              ]
            }
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
          SLACK_WEBHOOK_TYPE: INCOMING_WEBHOOK
    ```

=== "Email通知"

    ```yaml title="GitHub標準のEmail通知"
    # Settings → Notifications → Actions
    # ワークフロー実行結果のメール通知を有効化
    ```

=== "Teams通知"

    ```yaml title="Microsoft Teams通知"
    - name: Notify Teams
      if: always()
      uses: aliencube/microsoft-teams-actions@v0.8.0
      with:
        webhook_uri: ${{ secrets.TEAMS_WEBHOOK_URL }}
        title: Deployment Result
        summary: ${{ job.status }}
        text: |
          Repository: ${{ github.repository }}
          Status: ${{ job.status }}
    ```

---

### モニタリングとロギング 📊

デプロイのログを保存しておく応用例です（このリポジトリには未実装）。

```yaml title="ログ保存とメトリクス（応用例）"
jobs:
  terraform_apply:
    steps:
      - name: Terraform Apply
        id: apply
        shell: bash  # pipefailが有効になり、applyの失敗がteeで隠れない
        run: |
          terraform apply -no-color -auto-approve | tee apply.log
      
      - name: Upload logs
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: terraform-logs-${{ github.run_number }}
          path: apply.log
          retention-days: 90
      
      - name: Record metrics
        if: always()
        run: |
          echo "Resources created: $(grep -c 'Creation complete' apply.log)"
          echo "Resources updated: $(grep -c 'Modifications complete' apply.log)"
          echo "Resources destroyed: $(grep -c 'Destruction complete' apply.log)"
```

保存するのはログ（`apply.log`）だけです。StateはAzure Storage上にあってランナーには無いですし、秘密情報を含むこともあるのでArtifactには入れません。

---

### 完全なワークフロー例 🏁

最終的な本番運用ワークフローです。`ci.yaml` はこのリポジトリの実物そのまま、`cd.yaml` は実物の最後に通知ジョブ（応用）を足した例です。

```yaml title=".github/workflows/ci.yaml（完全版）"
---
name: 01 Azure Landing Zones Continuous Integration
on:
  pull_request:
    branches:
      - main
  workflow_dispatch:
    inputs:
      terraform_cli_version:
        description: 'Terraform CLI Version'
        required: true
        default: 'latest'
        type: string

jobs:
  validate_and_plan:
    uses: <あなたのgithub組織名>/alz-mgmt-templates/.github/workflows/ci-template.yaml@main
    name: 'CI'
    permissions:
      id-token: write
      contents: read
      pull-requests: write
    with:
      root_module_folder_relative_path: '.'
      terraform_cli_version: ${{ inputs.terraform_cli_version }}
```

```yaml title=".github/workflows/cd.yaml（完全版 + 通知ジョブを追加した例）"
---
name: 02 Azure Landing Zones Continuous Delivery
on:
  push:
    branches:
      - main
  workflow_dispatch:
    inputs:
      terraform_action:
        description: 'Terraform Action to perform'
        required: true
        default: 'apply'
        type: choice
        options:
          - 'apply'
          - 'destroy'
      terraform_cli_version:
        description: 'Terraform CLI Version'
        required: true
        default: 'latest'
        type: string

jobs:
  plan_and_apply:
    uses: <あなたのgithub組織名>/alz-mgmt-templates/.github/workflows/cd-template.yaml@main
    name: 'CD'
    permissions:
      id-token: write
      contents: read
    with:
      terraform_action: ${{ inputs.terraform_action }}
      root_module_folder_relative_path: '.'
      terraform_cli_version: ${{ inputs.terraform_cli_version }}

  # ↓ここから下は応用例（このリポジトリには未実装）
  notify:
    needs: plan_and_apply
    if: always()
    runs-on: ubuntu-latest
    steps:
      - name: Notify Slack
        uses: slackapi/slack-github-action@v1
        with:
          payload: |
            {
              "text": "Deployment ${{ needs.plan_and_apply.result }}"
            }
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
          SLACK_WEBHOOK_TYPE: INCOMING_WEBHOOK
```

わかりますか？実際の運用ワークフローは意外とシンプルです。複雑なロジックはテンプレート側に集約しています。

---

## まとめ 📝

この章で学んだこと：

### ✅ Part 1: 再利用可能ワークフローの理解 ♻️

- 再利用可能ワークフローとは
- テンプレートリポジトリの設計
- inputs/secrets/outputsの定義
- 実際のテンプレート例

### ✅ Part 2: 環境設定とデプロイ戦略 🏞️

- Environmentsの作成
- Protection rulesの設定
- Plan環境とApply環境の分離
- 承認フローの設計

### ✅ Part 3: Plan/Apply自動化 🤖

- Terraform Planワークフロー
- Terraform Applyワークフロー
- PR時の自動Plan
- エラーハンドリング

### ✅ Part 4: 本番運用のワークフロー設計 🏢

- ブランチ戦略
- レビュー承認フロー
- mainブランチ保護ルール
- ロールバック戦略
- 通知設定

これで、実践編（2〜4章）で何度も動かしてきたCI/CDの中身が、すべてつながりましたね。

---

## 練習問題 🏋️‍♂️

理解度チェックです。休憩中に考えてみましょう。

### 問題1 ❓
再利用可能ワークフローを使う理由は何ですか？

### 問題2 ❓
`terraform plan`を実行するタイミングはいつですか？

### 問題3 ❓
本番環境（`main`ブランチ）へのデプロイに承認を必要とするには、  
どの機能を使いますか？

---

## 練習問題の答え 📝

### 答え1 💡
同じワークフローを複数の環境で使い回せるからです。

```yaml
# 再利用可能ワークフロー（.github/workflows/terraform.yml）
name: Terraform Workflow
on:
  workflow_call:
    inputs:
      environment:
        required: true
        type: string

jobs:
  terraform:
    runs-on: ubuntu-latest
    environment: ${{ inputs.environment }}  # 渡された環境で実行
    steps:
      - run: terraform plan
      - run: terraform apply -auto-approve
```

```yaml
# 開発環境用（.github/workflows/dev.yml）
on: push
jobs:
  deploy:
    uses: ./.github/workflows/terraform.yml
    with:
      environment: dev

# 本番環境用（.github/workflows/prod.yml）
on: push
jobs:
  deploy:
    uses: ./.github/workflows/terraform.yml
    with:
      environment: prod
```

コードの重複を避けられます。

このリポジトリでも、`ci.yaml`・`cd.yaml`、そして4章で作ったドリフト検出ワークフローが、`alz-mgmt-templates` のテンプレートを呼び出していましたね。

### 答え2 💡
Pull Requestの作成・更新時（CI）と、mainブランチへのマージ後・Applyの直前（CD）です。

```yaml
# PRでplan実行
on:
  pull_request:
    branches:
      - main

jobs:
  plan:
    steps:
      - run: terraform plan  # 変更内容を確認
```

```yaml
# mainブランチへのプッシュ（マージ）時はapply前にplan
on:
  push:
    branches:
      - main

jobs:
  plan:
    steps:
      - run: terraform plan
  
  apply:
    needs: plan  # plan成功後（承認後）にapply
    steps:
      - run: terraform apply -auto-approve
```

### 答え3 💡
Environment Protection Rulesを使います。

```yaml
# ワークフロー定義
jobs:
  deploy:
    environment: production  # ← 環境を指定
    steps:
      - run: terraform apply
```

GitHub Settings → Environments → production:

- ✅ **Required reviewers**: 承認者を指定
- ✅ **Wait timer**: デプロイ前の待機時間
- ✅ **Deployment branches**: `main`ブランチのみ許可

承認者がApproveするまでデプロイが実行されません。

---

## おつかれさまでした！🎉

ここまで読んでくれて本当にありがとうございます！

ランディングゾーンの実際の作り方、実践的な運用方法、かなり深いところまで一緒に歩んできました。

この教科書には最新の技術がつめこまれているので、今のあなたは読む前より数段レベルアップしてるはずです✨

この教科書が、あなたのクラウドエンジニア人生の助けになれば嬉しいです。


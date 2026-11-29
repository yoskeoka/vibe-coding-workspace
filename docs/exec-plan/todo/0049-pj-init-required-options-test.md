# 0049 `pj init` のテストfixtureをWorkspace Repoの選択肢に合わせる

> **Execution**: Use `/execute-task` to implement this plan. After implementation is complete, use `/review-task` to prepare and create the PR.

## 目的と完了条件

仕様に記載した `Workspace Repo` の選択肢を `setup.sh` の管理対象に合わせ、`TestRunInitProvisionsFieldsAndRefreshesCache` が再同期後のProject schemaをsetup由来の選択肢で表すようにする。`pj init` の動作は変更しない。`tools/pj` moduleのテストが通り、実装PRの最新headで必要なchecksがgreenになった時点で完了とする。

## 参照箇所

- `docs/specs/triage-tasks.md` section 3 Minimum project fields: 現在の `Workspace Repo` 表示値とsetup metadataから導出する要件。
- `setup.sh` の `REPOS`: workspaceが管理するrepository URL。
- `tools/pj/internal/pj/app_test.go` の `TestRunInitProvisionsFieldsAndRefreshesCache`: 2回目のsync結果が静的な `compatibleWorkflowFields()` fixtureを使用している。
- `tools/pj/internal/pj/repo_options.go` の `deriveWorkspaceRepoOptions`: `setup.sh` とworkspace repositoryから選択肢を導出する。
- `tools/pj/internal/pj/types.go` の `workflowFieldSchemasForCache` と `tools/pj/internal/pj/github_test.go` の `compatibleWorkflowFields`: fixtureで使う動的・静的なworkflow field schema。

## 変更箇所

- (MODIFY) `docs/specs/triage-tasks.md`: setup由来の現行値 `reversi-ai-arena` と `dungeon-game-ai-arena` を追記する。
- (MODIFY) `tools/pj/internal/pj/app_test.go`: init処理と同じrepository metadataから再同期後の `Workspace Repo` 選択肢を作り、管理対象repositoryの追加でfixtureが古くならないようにする。

## ブラックボックス仕様の変更

現在のworkspaceで使う `Workspace Repo` の選択肢に、`setup.sh` の全repository basenameと `vibe-coding-workspace` を含める。既存の導出と互換性判定の動作は変更しない。

## Addresses

N/A - 関連するlocal issueまたはexternal issueなし。

## 実施順序と依存関係

1. 仕様の現行選択肢一覧を更新する。
2. `runInit` テストの再同期field fixtureをsetup由来のrepository optionで作る。仕様更新に続けて行い、production codeは変更しない。
3. `tools/pj` moduleのテストとworkspace workflow linterを実行する。実装PRを用意し、最新headのchecksを確認する。

作業は順番に行い、並列作業は不要。

## 検証

- `tools/pj` から `go test ./...` を実行する。
- workspace rootから `./tools/workflow-lint.sh --mode=pre-push` を実行し、fixable findingを解消する。
- 実装PRの最新headでrequired checksが通ることを確認する。

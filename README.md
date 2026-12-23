[English](#english) | [日本語](#日本語)

---

## English

### skills-react-state-review

> Reviews React component state design for derived state, mutation bugs, and missing keys

A [Claude Code](https://claude.ai/code) skill that catches common React state anti-patterns before they cause bugs: state that should be computed, mutations that bypass re-renders, missing list keys, and over-use of useEffect for synchronization.

#### Install

```bash
git clone https://github.com/torifo/skills-react-state-review /tmp/skills-react-state-review
cp -r /tmp/skills-react-state-review/react-state-review ~/.claude/skills/
```

#### Usage

Use when reviewing a React component's state structure, debugging re-render issues, or before merging components with multiple `useState` hooks.

**What it catches:**

| Anti-pattern | Fix |
|---|---|
| `useState` for derived value | Compute inline or `useMemo` |
| Direct state mutation | Use immutable update (`[...arr, item]`) |
| Missing `key` in list | Add stable unique key |
| `useEffect` for sync logic | Move to event handler |
| Duplicate state | Single source of truth |

---

## 日本語

### skills-react-state-review

> Reactの状態設計を派生状態・mutationバグ・keyの欠如でレビューする

[Claude Code](https://claude.ai/code) のスキル。バグになる前にReactの状態アンチパターンを検出します。計算すべき状態のuseState化、再レンダリングをバイパスするmutation、listのkey欠如、同期ロジックへのuseEffectの過剰使用などを検出します。

#### インストール

```bash
git clone https://github.com/torifo/skills-react-state-review /tmp/skills-react-state-review
cp -r /tmp/skills-react-state-review/react-state-review ~/.claude/skills/
```

#### 使い方

Reactコンポーネントの状態構造をレビューするとき、再レンダリングの問題をデバッグするとき、または複数の`useState`フックを持つコンポーネントをマージする前に使います。

**検出対象:**

| アンチパターン | 修正 |
|---|---|
| 派生値への`useState` | インライン計算または`useMemo` |
| stateの直接変更 | イミュータブルな更新（`[...arr, item]`） |
| リストの`key`欠如 | 安定したユニークなkeyを追加 |
| 同期ロジックへの`useEffect` | イベントハンドラに移動 |
| 重複したstate | 単一の情報源 |

---

## License / ライセンス

[MIT](LICENSE) © 2026 torifo

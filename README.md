# request-intent

依頼を受けたときや範囲が変わったときに、作業の種類を選ぶ前に使うスキルです。相談で求められた回答と、実行を委任された作業の範囲を判断します。具体的な作業手順は、選んだ作業のスキルが担当します。

## 導入

作業リポジトリの `AGENTS.md` で、大分類を選ぶ手順の直前に次の案内を置きます。

> 依頼を受けたときや範囲が変わったときは、[request-intent](https://github.com/supersovaa/request-intent/blob/main/SKILL.md) で求められた成果と実行範囲を判断する。

[repository-skill-routing](https://github.com/supersovaa/repository-skill-routing) を使う場合は、[SKILL.md](SKILL.md) の呼び出し経路を登録してください。

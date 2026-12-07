# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.21 | 0.13 | 1.00 | 948 | 8497 | live |
| base-tool-few | tool | few | 0.41 | 0.40 | 1.00 | 1923 | 9861 | live |
| base-sql-few | sql | few | 0.20 | 0.13 | 0.66 | 471 | 2523 | live |
| adapted-tool-zero | tool | zero | 1.00 | 1.00 | 1.00 | 1033 | 2986 | live |
| adapted-sql-few | sql | few | 0.34 | 0.30 | 1.00 | 471 | 1489 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.4,
  "adapted": 1.0
 },
 "tokens_per_solved": {
  "base_best": 9861,
  "adapted": 2986
 },
 "regression": {
  "contract": "sql",
  "base": 0.1333,
  "adapted": 0.3,
  "delta": 0.1667
 }
}
```

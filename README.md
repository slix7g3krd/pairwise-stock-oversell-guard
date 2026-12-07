# pairwise-stock-oversell-guard

## 领域

应用开发

## 主题

库存扣减防超卖

## 说明

扣减按原子、校验按最终一致、超卖按熔断。

## 目录

- `fullstack/__init__.py`
- `fullstack/stock.py`：15 个待实现函数，当前全部抛出 `NotImplementedError`
- `tests/test_stock.py`：15 个参数化用例
- `conftest.py`：把仓库根目录加入 `sys.path`

## 运行

```bash
python -m pytest -q
```

初始状态：15 个用例全部失败。

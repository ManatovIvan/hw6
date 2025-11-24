# Домашнее задание №6: Банковский счёт

Реализация классов для моделирования банковского счёта с историей операций.

## Установка

```bash
pip install jupyter
```

Или используйте Google Colab.

## Использование

### Обычный счёт

```python
acc = Account("Иван Петров", 1000)
acc.deposit(500)        # пополнение
acc.withdraw(300)       # снятие
print(acc.get_balance())  # текущий баланс
print(acc.get_history())  # история операций
```

### Кредитный счёт

```python
credit = CreditAccount("Мария Иванова", 500, credit_limit=1000)
credit.withdraw(800)  # можно уйти в минус
print(credit.get_available_credit())  # доступный лимит
```

## Структура истории

Каждая операция содержит:
- `type` - тип операции (deposit/withdraw)
- `amount` - сумма
- `datetime` - дата и время
- `balance_after` - баланс после операции
- `status` - статус (success/fail)
- `credit_used` - использовался ли кредит (только для CreditAccount)

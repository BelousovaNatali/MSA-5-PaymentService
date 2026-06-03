# Таблица переходов состояний платежной транзакции OrchestrPay

| Исходное состояние     | Переходное состояние   | Событие                                          |
|:-----------------------|:-----------------------|:-------------------------------------------------|
| - (начало)             | **INITIATE_PAYMENT**   | Создан новый платеж                              |
| **INITIATE_PAYMENT**   | **HOLD_PAYMENT**       | Списание/блокировка средств клиента              |
| **INITIATE_PAYMENT**   | **REVERSE_PAYMENT**    | Отмена до списания                               |
| **HOLD_PAYMENT**       | **CHECK_FRAUD**        | Списание успешно, отправлен запрос во FraudCheck |
| **HOLD_PAYMENT**       | **REVERSE_PAYMENT**    | Ошибка списания                                  |
| **CHECK_FRAUD**        | **PROCESS_PAYMENT**    | Fraud вернул ALLOW                               |
| **CHECK_FRAUD**        | **REVERSE_PAYMENT**    | Fraud вернул BLOCK (мгновенный возврат)          |
| **CHECK_FRAUD**        | **WAIT_MANUAL_REVIEW** | Fraud вернул MANUAL                              |
| **WAIT_MANUAL_REVIEW** | **PROCESS_PAYMENT**    | Оператор одобрил                                 |
| **WAIT_MANUAL_REVIEW** | **REVERSE_PAYMENT**    | Оператор отклонил                                |
| **WAIT_MANUAL_REVIEW** | **PROCESS_PAYMENT**    | CUT_OFF_TIMEOUT                                  |
| **PROCESS_PAYMENT**    | **CONFIRM_PAYMENT**    | Перевод контрагенту успешен                      |
| **PROCESS_PAYMENT**    | **REVERSE_PAYMENT**    | Ошибка перевода                                  |
| **REVERSE_PAYMENT**    | - (терминальное)       | -                                                |
| **CONFIRM_PAYMENT**    | - (терминальное)       | -                                                |
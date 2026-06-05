# Таблица переходов состояний платежной транзакции OrchestrPay

| Исходное состояние     | Переходное состояние   | Событие                                          |
|:-----------------------|:-----------------------|:-------------------------------------------------|
| - (начало)             | **INITIATE_PAYMENT**   | Создан новый платёж                              |
| **INITIATE_PAYMENT**   | **DEBIT_PAYMENT**      | Списание средств клиента                         |
| **INITIATE_PAYMENT**   | **REVERSE_PAYMENT**    | Отмена до списания                               |
| **DEBIT_PAYMENT**      | **CHECK_FRAUD**        | Списание успешно, отправлен запрос во FraudCheck |
| **DEBIT_PAYMENT**      | **REVERSE_PAYMENT**    | Ошибка списания                                  |
| **CHECK_FRAUD**        | **PROCESS_PAYMENT**    | Fraud вернул ALLOW                               |
| **CHECK_FRAUD**        | **REVERSE_PAYMENT**    | Fraud вернул BLOCK (мгновенный возврат)          |
| **CHECK_FRAUD**        | **WAIT_MANUAL_REVIEW** | Fraud вернул MANUAL                              |
| **CHECK_FRAUD**        | **NOTIFY_SECURITY**    | Fraud вернул BLOCK → уведомление ИБ              |
| **WAIT_MANUAL_REVIEW** | **PROCESS_PAYMENT**    | Оператор одобрил                                 |
| **WAIT_MANUAL_REVIEW** | **REVERSE_PAYMENT**    | Оператор отклонил                                |
| **WAIT_MANUAL_REVIEW** | **PROCESS_PAYMENT**    | CUT_OFF_TIMEOUT                                  |
| **WAIT_MANUAL_REVIEW** | **NOTIFY_SECURITY**    | Оператор отклонил → уведомление ИБ               |
| **PROCESS_PAYMENT**    | **CONFIRM_PAYMENT**    | Перевод контрагенту успешен                      |
| **PROCESS_PAYMENT**    | **REVERSE_PAYMENT**    | Ошибка перевода                                  |
| **CONFIRM_PAYMENT**    | **NOTIFY_CUSTOMER**    | Платёж успешно завершён → уведомление клиента    |
| **REVERSE_PAYMENT**    | **NOTIFY_CUSTOMER**    | Возврат средств выполнен → уведомление клиента   |
| **NOTIFY_CUSTOMER**    | - (конец)              | -                                                |
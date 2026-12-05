# Инструкция по запуску

### Переменные

| Переменная | По умолчанию | Зачем менять |
| --- | --- | --- |
| `opensearch_version` | `3.8.0` | Фиксирует одинаковую версию сервера и Dashboards. |
| `opensearch_cluster_name`, `opensearch_node_name` | `opensearch-lab`, имя хоста в inventory | Позволяют отличать стенды в API и логах. |
| `opensearch_bind_address`, `opensearch_http_port` | `127.0.0.1`, `9200` | Выбирают интерфейс и порт REST API. |
| `opensearch_dashboards_bind_address`, `opensearch_dashboards_port` | `127.0.0.1`, `5601` | Позволяют настроить адрес и порт интерфейса. |
| `opensearch_api_host` | `127.0.0.1` | Локальный адрес, по которому задачи Ansible на целевой машине обращаются к службам. |
| `opensearch_heap` | `1g` | Ограничивает память JVM на учебной VM. |
| `opensearch_max_map_count` | `262144` | Устанавливает минимальный лимит карт памяти для индексирования Lucene. |
| `opensearch_readiness_retries`, `opensearch_readiness_delay` | `30`, `5` секунд | Позволяют учитывать длительность старта на машине с ограниченными ресурсами. |
| `opensearch_security_lab_enabled` | `true` | Управляет созданием ролей, трёх пользователей и потока logs из ЛР2. |

Пароли принимаются из переменных окружения машины, на которой запущен Ansible. Пароль `OS_ADMIN_PASSWORD` задаёт начальный доступ `admin` при установке. Пароли `ADMIN` и `DASHBOARDS` инициализируются при первом запуске на чистой машине. Используйте те же значения при повторном прогоне. У каждой учётной записи должен быть свой пароль со строчными и прописными буквами, цифрами и специальными символами.

### Запуск

Выполните в WSL или другом Linux, из каталога `lab1-2-opensearch`.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export LAB_SSH_HOST='IP_ВАШЕЙ_LINUX_МАШИНЫ'
export LAB_SSH_USER='ubuntu'
ssh "$LAB_SSH_USER@$LAB_SSH_HOST"
```

После проверки SSH выйдите с удалённой машины командой `exit` и выполните на управляющей машине:

```bash
for name in ADMIN DASHBOARDS WRITER READER CLUSTER_ADMIN; do
  read -rsp "Пароль OS_${name}_PASSWORD: " "OS_${name}_PASSWORD"
  printf '\n'
  export "OS_${name}_PASSWORD"
done

ansible opensearch_nodes -m ping
ansible-playbook site.yml
```

Для отдельного запуска ЛР1 добавьте `-e '{"opensearch_security_lab_enabled": false}'`. В таком случае нужны только `ADMIN` и `DASHBOARDS`. При sudo с паролем добавьте к запуску playbook `--ask-become-pass`.

Откройте SSH-туннель. Эту же команду можно выполнить в отдельном окне Windows PowerShell, подставив свои имя пользователя и IP.

```bash
ssh -N -L 9200:127.0.0.1:9200 -L 5601:127.0.0.1:5601 ubuntu@IP_ВАШЕЙ_LINUX_МАШИНЫ
```

В другом окне выполните `curl -k -u admin 'https://127.0.0.1:9200/_cluster/health?pretty'`. В PowerShell используйте `curl.exe`. Пароль `admin` будет запрошен интерактивно. Откройте `http://127.0.0.1:5601` и войдите этим же пользователем. На целевой машине можно проверить `systemctl is-active opensearch opensearch-dashboards` и `systemctl is-enabled opensearch opensearch-dashboards`. В отчёт приложите фактический вывод cluster health, состояние обеих служб и при необходимости скриншот Dashboards.

## ЛР 2. Роли и Molecule

В роли используются `roles`, `internalusers` и `rolesmapping` Security REST API. Для лабораторных учётных записей назначены отдельные прямые сопоставления по имени пользователя. Через `_index_template/lab-logs` создаётся template для потока `logs` с полями `@timestamp`, `message` и `lab_run`. Поток создаёт администратор. Записывающей роли достаточно прав записи на поток. Она получает технические действия bulk для индексации. Права чтения и управления кластером у неё отсутствуют.

| Пользователь | Права | Ожидаемые запреты |
| --- | --- | --- |
| `lab_logs_writer` | Запись в поток `logs`. | Поиск, запись в другие индексы, cluster health. |
| `lab_logs_reader` | Чтение индексов и потоков, чьи имена подходят под `logs*`. | Запись, удаление индекса, чтение постороннего индекса. |
| `lab_cluster_admin` | Получение информации о кластере и изменение cluster settings. | Чтение и запись документов в индексах. |

```bash
molecule test
```

Если sudo на целевой машине требует пароль, перед запуском отдельно выполните `read -rsp 'Пароль sudo: ' ANSIBLE_BECOME_PASS`, введите пароль, затем выполните `export ANSIBLE_BECOME_PASS`. Успешная проверка выводит имя хоста `search01` в `PLAY RECAP`.

Molecule через тот же inventory запускает проверку синтаксиса, применяет роль, повторно применяет её для проверки идемпотентности и выполняет четыре группы проверок. Группа 0 проверяет службы, состояние кластера, доступность Dashboards и наличие backing index. Группа 1 записывает событие и требует HTTP 403 для запрещённых действий. Группа 2 находит то же событие и проверяет запреты. Группа 3 читает настройки, состояние и версию кластера, а также проверяет отказ в доступе к данным. После прогона тестовый документ и созданные для проверки временные индексы удаляются. Машина и установленные службы остаются доступны. Можно повторить одну фазу командой `molecule verify`.

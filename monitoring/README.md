# Мониторинг учебной VM

Стек собирает метрики Ubuntu Server и Docker-контейнеров. Node Exporter публикует метрики VM, cAdvisor публикует метрики контейнеров, Prometheus опрашивает оба источника, а Grafana строит графики по данным Prometheus.

## Запуск

Скопируйте каталог на выделенную учебную VM с Ubuntu Server 24.04, обычным Docker Engine с каталогом `/var/lib/docker` и Docker Compose V2. cAdvisor запускается с привилегиями и доступом к данным Docker. Для VM рекомендуются 2 vCPU, 4 ГиБ RAM и 4 ГиБ свободного места. Порты 3000, 9090, 9100 и 18080 должны быть свободны.

Из каталога с файлами конфигурации выполните:

```sh
sudo docker compose config -q
sudo docker compose run --rm --no-deps --entrypoint /bin/promtool \
  prometheus check config /etc/prometheus/prometheus.yml
sudo docker compose up -d
sudo docker compose ps
```

С Mac или другого управляющего узла откройте туннель, подставив свои параметры SSH для VM:

```sh
ssh -N -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:9090:127.0.0.1:9090 \
  -L 127.0.0.1:3000:127.0.0.1:3000 devops@АДРЕС_VM
```

Откройте Prometheus по адресу `http://127.0.0.1:9090/targets`. Проверьте, что `prometheus`, `node` и `cadvisor` имеют состояние UP. Откройте Grafana по адресу `http://127.0.0.1:3000`, при первом входе смените пароль учётной записи администратора и импортируйте `dashboard.json` через меню Dashboards. Источник данных с UID `prometheus-lab` создаётся из `datasources.yml`.

## Остановка и хранение

Команда `sudo docker compose down` останавливает стек и сохраняет тома. В `prometheus-data` хранятся временные ряды, а в `grafana-data` — база Grafana с дашбордом и пользователями. Команда `down -v` удаляет оба тома и данные в них. В репозитории хранятся конфигурация и экспорт дашборда.

Welcome to the prometheus-demo wiki!

# Prometheus

localhost:9090

Собирает метрики в определённом формате с хостов.

Файл prometheus.yml содержит простую конфигурацию для Prometheus.

Параметр	Назначение
scrape_interval	Как часто прометей будет забирать (скрапить) метрики с хостов
scrape_timeout	Если скрапинг не завершится за время заданное в этом параметре, тогда случится timeout
external_labels	Список меток и значений присваемых временным рядам при взаимодействии с Prometheus (remote storage, alertmanager, federation)
evaluation_interval	Интервал вычисления alert\record rules
scrape_configs	Конфигурация задач на сбор метрик с экспортеров или с помощью федерации
В данной конфигурации Prometheus каждые 15 секунд будет собирать собственные метрики и метрики postgres отдаваемые через postgres_exporter

# Alertmanger
# Grafana
# Анализ спроса на цифровую технику на Amazon

В [research.ipynb](research.ipynb) исследуются покупки цифровой техники в американской панели Amazon за 2018–2022 годы. Спрос измеряется количеством приобретённых единиц в выборке. Результаты охватывают смартфоны, планшеты, ноутбуки, настольные ПК и игровые приставки.

## Интерактивный дашборд

[Открыть дашборд на GitHub Pages](https://pan1code.github.io/digital-tech-demand-analysis/dashboard/)

13 диаграмм показывают динамику и сезонность покупок, географию спроса, ценовые сегменты, характеристики техники и результаты прогнозирования. Можно отфильтровать покупки по периоду, категории, штату США и ценовому сегменту, а затем скачать выбранный срез в CSV. Дашборд открывается в браузере без установки Python.

## Запуск

Из корня репозитория установите зависимости. Для проверенного прогона использован Python 3.12.

```bash
python -m pip install -r requirements.txt nbconvert
```

Разместите кеш источников в `data/raw/`.

| Источник | Файлы и способ получения |
| --- | --- |
| [Покупки Amazon, Harvard Dataverse](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/YGLYDY) | Оригинальный `amazon-purchases.csv` либо локальный `amazon-purchases.csv.zip` с одноимённым CSV внутри. Ноутбук проверяет схему и MD5. В первую очередь используйте локальный файл, поскольку API Dataverse может не ответить. Опциональный URL зеркала того же ZIP задаётся через `COURSEWORK_PURCHASES_URL`. |
| [Frankfurter v2](https://frankfurter.dev/) | `fx_USD_{CNY,JPY,KRW,TWD}_2018_2022.json`. При первом сетевом запуске ноутбук запрашивает исторические ряды. При повторном запуске он читает кеш. |
| [Open Icecat, инструкция по XML](https://iceclog.com/manual-icecat-product-xmls-batch-processing/) | Оригинальные карточки `data/raw/icecat/*.xml` или `*.xml.gz`. При сетевом запуске нужен собственный `ICECAT_TOKEN` или ввод токена в интерактивном Jupyter. Сетевой поиск использует английский XML-индекс и артикулы. Версия каталога и доступность карточек меняются со временем. |
| [Amazon Reviews 2023](https://huggingface.co/datasets/McAuley-Lab/Amazon-Reviews-2023) | Три исходных архива `Electronics.jsonl.gz`, `Cell_Phones_and_Accessories.jsonl.gz`, `Video_Games.jsonl.gz` либо локальные файлы `*_selected.jsonl.gz`, отфильтрованные тем же ноутбуком для тех же ASIN и дат. Точные имена кеша включают хеш списка ASIN и периода. При первом запуске доступны [сжатые архивы McAuley Lab](https://mcauleylab.ucsd.edu/public_datasets/data/amazon_2023/raw/review_categories/) и [официальные исходные JSONL на Hugging Face](https://huggingface.co/datasets/McAuley-Lab/Amazon-Reviews-2023/tree/main/raw/review_categories). Прочитать исходные архивы целиком может быть долго. |

Для повторного запуска с полным кешем выполните:

```bash
COURSEWORK_OFFLINE=1 jupyter nbconvert --to notebook --execute research.ipynb \
  --output research_executed.ipynb --ExecutePreprocessor.timeout=1800
```

Для первичного сетевого прогона запустите ячейки из корня проекта в Jupyter и оставьте `COURSEWORK_OFFLINE` незаданным. Флаги `COURSEWORK_DOWNLOAD_REVIEWS=0` и `COURSEWORK_DOWNLOAD_ICECAT=0` отключают соответствующие сетевые шаги. Ноутбук по-прежнему читает существующий кеш. Полный автономный прогон требует всех четырёх источников. Архивы, локальные таблицы и токены хранятся вне Git.

## Результаты

В ноутбуке показаны покрытие Icecat по категориям и признакам, поправка Холма для поисковых корреляций и тестовый прогноз 2022 года с двумя наивными моделями. Обработанные данные записываются в `data/processed/`. Основные таблицы проверки в `results/` включают `xml_coverage_by_category.csv`, `icecat_match_audit.csv`, `correlations.csv`, `fx_correlations.csv`, `model_metrics.csv`, `historical_source_timings.csv` и `local_source_timings.csv`.

Результаты, ограничения и статус проверки приведены в [TEST_STATUS.md](TEST_STATUS.md).

<!-- ICECAT_MODEL_ENRICHMENT_V1 -->

## Расширение Icecat по модели
Проверенные пары и аудит находятся в `model_enrichment/`. Историческое покрытие 114 ASIN / 223 единицы выросло до 223 ASIN / 776 единиц (18,46%). В финальном прогоне разобраны 426 оригинальных XML-карточек. Для повтора необходимы оригинальные XML, указанные в справочнике, и остальные кеши источников. Новый раздел формирует `model_month_verified.parquet`, `model_specs_verified.parquet` и таблицы покрытия. RAM и накопитель не переносятся между конфигурациями. Прогнозные модели не изменены; расширенный XML используется в отдельном описательном эксперименте. Файлы `model_enrichment/` необходимы для исполнения этого раздела и содержат справочник проверенных соответствий и аудит, а не полный исходный каталог. Первичная загрузка из пустого каталога не проверена.

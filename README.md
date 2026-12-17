# Обработка группы PDF-файлов

## Техническое задание

> Необходимо написать скрипт для пакетной работы с pdf.\
> Задача: есть набор отчетов (150шт) в каждом из которых есть титульный лист, титульный лист печатается и подписывается.\
> Дальше нужно автоматизировать замену титульного листа в файлах с отчетами,\
> т.е. – удалить неподписанный лист и на его место вставить подписанный.

![Иллюстрация к проекту](https://github.com/Ubermensch124/pdf_merger/blob/master/%D0%9E%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5%20%D0%B7%D0%B0%D0%B4%D0%B0%D0%BD%D0%B8%D1%8F.jpg)

Использованные библиотеки:

- fire (для работы с CLI)
- PyPDF2

[Собранный docker image](<https://hub.docker.com/r/ubermensch124/pdf_merger/tags>)

---

**Алгоритм запуска**:

- Скачать Docker
- Создать директорию с двумя папками: изначальные pdf и обновленные титульные листы
- Открыть терминал и вставить следующие команды:

    ```bash
    :: путь до директории с нужными папками
    set DIR_PATH=C:/Users/User/Desktop/files
    :: название папки с pdf
    set PDF=raw_files
    :: название папки с титульными листами
    set LIST=new_list
    
    docker pull ubermensch124/pdf_merger
    docker run --rm -v %DIR_PATH%:/app/files/ ubermensch124/pdf_merger %PDF% %LIST%

    start %DIR_PATH%/result
    echo "Для выхода нажмите enter"
    ```

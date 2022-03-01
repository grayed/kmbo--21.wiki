## Первоначальная настройка

### Подключение к GitHub

Если в Visual Studio не подключена учётная запись GitHub, это нужно сделать.
Иначе отправка изменений из локального репозитория может не работать.
Для подключения необходимо открыть Visual Studio и открыть окно управления учётными записями:

![Visual Studio user profiles button](images/vs/user-profiles-button.png)

![Visual Studio account settings](images/vs/account-settings.png)

В этом окне нужно добавить свою учётную запись на GitHub:

![Visual Studio add GitHub account](images/vs/add-github-account.png)

### Подготовка локального репозитория

Запустите Visual Studio 2019 или 2022 (в более ранних версиях нет встроенной
поддержки [Git](https://git-scm.com/)).
В стартовом окне нажмите кнопку «Clone repository» («Клонировать репозиторий»):

![Visual Studio start window](images/vs/start.png)

В верхнем поле введите в качестве адреса репозитория
`https://github.com/LOGIN/kmbo--21`, где `LOGIN` - ваш логин на GitHub.
Ниже можно указать папку, в которую будет склонирован рабочий репозиторий;
по умолчанию это `C:\Users\ПОЛЬЗОВАТЕЛЬ\Source\repos\kmbo--21`.

![Visual Studio repository clone window](images/vs/repo-clone.png)

После нажатия кнопки «Clone» («Клонировать») рабочий репозиторий будет скопирован
на ваш компьютер в указанную папку, Visual Studio его (репозиторий) просканирует
и подготовит к работе.

Чтобы иметь возможность получать обновления из преподавательского репозитория,
нужно добавить его в соответствующий список:

![Visual Studio manage remotes](images/vs/manage-remotes.png)
![Visual Studio remotes window](images/vs/remotes.png)
![Visual Studio add sensei remote window](images/vs/sensei-remote.png)

Должно получиться следующее:

![Visual Studio add sensei remote window](images/vs/sensei-remote-added.png)

## Рабочий процесс

В Visual Studio исторически используются понятия «solution» («решение») и
«project» («проект»).
Проектом называется набор файлов, из которых в процессе сборки получается
один результирующий компонент (исполняемый файл).
Решение же объединяет логически проекты в единое визуальное пространство.
В то же время в CMake нет явного разделения, а директивы, описывающие выходные файлы,
могут быть разбросаны по всему дереву исходных текстов.
Поэтому, чтобы проще было разобраться, каждая работа считается отдельным проектом
и размещается в отдельном каталоге.

Перед каждым новым рабочим сеансом следует убедиться, что вы не пропустили изменения
в преподавательском репозитории.
Для этого запросите синхронизацию с его последним состоянием:

![Visual Studio pull from sensei remote](images/vs/pull-from-sensei-remote.png)

Для выполнения работы откройте соответствующие файлы с помощью окна «Solution Explorer»,
и внесите требуемые изменения.
Если вы не видите файлов работы, нажмите 
Чтобы проверить результаты работы путём запуска написанной вами программы
нужно выбрать её из списка вверху окна Visual Studio:

![Visual Studio run target selection](images/vs/choose-run-target.png)

Если нужный пункт отсутствует в списке, очистите сначала кэш CMake:

![Visual Studio CMake cache clean](images/vs/clean-cmake-cache.png)

Убедившись, что всё работает (или наоборот, поняв, что требуется помощь преподавателя),
закрепите изменения в репозитории, указав их краткое описание,
и синхронизируйте локальный репозиторий с GitHub в окне «Git Changes» («Изменения Git»):

![Visual Studio commit](images/vs/repo-commit.png)


![Visual Studio commit](images/vs/repo-synchronize.png)

Если всё пройдёт успешно, вверху появится соответствующее уведомление:

![Visual Studio commit](images/vs/repo-synchronized.png)

При возникновении проблем обращайтесь к преподавателю посредством группы в Telegram.

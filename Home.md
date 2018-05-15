Welcome to the test_wiki rest_api_v3

# Актуальная версия
Все запросы, поступающие на `https://api.github.com` по умолчанию получают v3 версию `REST API`.
# Схема
Все запросы к [API](https://ru.wikipedia.org/wiki/API) поступают через `https://api.github.com` по протоколу HTTPS. Отправка и получение данных происходит в формате [JSON](https://ru.wikipedia.org/wiki/JSON)
Пустые поля в ответе не опускаются, им присваивается значение `null`

Даты возвращаются в формате ISO 860:

`YYYY-MM-DDTHH:MM:SSZ`

# Общее представление 
При запросе списка ресурсов, каждый элемент включает в себя ряд "общих"  параметров, которыми обладает данный ресурс. Это называется `общее представление` ресурса. Для API, вычисление некоторых параметров требует больших временных затрат, поэтому, в целях увеличения быстродействия, для получения детальной информации нужно выполнить отдельный запрос `(детальное представление)`.

**Пример:**

`GET /orgs/octokit/repos`

> При запросе списка репозиториев, вы получаете `общее представление` каждого из них.

# Детальное представление
При запросе конкретного ресурса, ответ включает в себя все параметры данного ресурса. Это называется `детальным представлением`. Стоит отметить, что при авторизация может влиять на количество деталей ресурса, используемых в представлении.

**Пример:**

`GET /repos/octokit/octokit.rb`

> При запросе конкретного репозитория, вы получаете `"детальное представление"` репозитория.
> По запросу мы получаем `"детальное представление` о репозитории octokit/octokit.rb


Detailed representations
When you fetch an individual resource, the response typically includes all attributes for that resource. This is the "detailed" representation of the resource. (Note that authorization sometimes influences the amount of detail included in the representation.)

Example: When you get an individual repository, you get the detailed representation of the repository. Here, we fetch the octokit/octokit.rb repository:

GET /repos/octokit/octokit.rb
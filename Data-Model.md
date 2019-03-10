## Описание тестируемого датасета

[Выбранный датасет](https://www.kaggle.com/jrobischon/wikipedia-movie-plots) содержит следующие поля:
* Год выпуска (Release Year)
* Название фильма (Title)
* Происхождение фильма (Origin/Ethnicity)
* Режиссеры (Director)
* Актерский состав (Cast)
* Жанр (Genre)
* Адрес страницы фильма на википедии (Wiki Page)
* Сюжет (Plot)

## Описание модели данных
Необходимо хранить два типа узлов - фильмы (метка Movie) и люди (метка Person), которые участвовали в его создании (актеры и режиссеры). Актеров и режиссеров будем разделять по типам связей (соответственно необходимо еще хранить и два типа связей - метки ACTED_IN и DIRECTED).
![data mockup](https://pp.userapi.com/c851224/v851224324/d443b/cfOTDJ55NqM.jpg)

## Вычисление примерного объема данных
У узлов с меткой *Movie* будет следующий набор свойств:
* _id - Vid = 4B
* title - string => Vt = 2B * Nt, где Nt = 10 в среднем => Vt = 20B
* released - int => Vr = 4B
* origin - string => Vo = 2B * No, где No = 10 в среднем => Vo = 20B
* genre - string => Vg = 2B * Ng, где Ng = 10 в среднем => Vg = 20B
* plot - string => Vp = 2B * Np, где Np = 200 в среднем => Vp = 400B

Суммарный объем памяти, занимаемый одним фильмом (сущностью)
 
**Vmovie** = Vid + Vt + Vr + Vo + Vg + Vp = 468B
#
У узлов с меткой *Person* будет следующий набор свойств:
* _id - Vid = 4B
* name - string => Vn = 2B * Nn, где Nn = 20 в среднем => Vn = 40B

Суммарный объем памяти, занимаемый одним человеком 

**Vperson** = Vid + Vn = 44B
#
Также необходимо хранить _id для каждого типа отношений (ACTED_IN и DIRECTED) 

=> **Vact** = **Vdir** = **Vrel** = 4B
#
В среднем в каждом фильме снимается 5 актеров, каждый фильм создавали 2 режиссера.  
Следовательно суммарный объем для хранения одного фильма будет равен:

**V** = Vmovie + (5 + 2) * (Vperson + Vrel) = 468B + 7 * 48B = 804B
#
Датасет содержит почти что 35000 фильмов, следовательно хранение всех фильмов в Neo4j займет около 26Mb (датасет доступен для скачивания в размере 30Mb)

## Сравнение количества запросов в модели
* Пример запроса на создание узла, хранящего в себе фильм

`CREATE (TheMatrix:Movie {title:'The Matrix', released:1999, origin:'American', genre:'epic', plot:'A programmer is 
brought back to reason and reality when learning he was living in a program created by gigantic machines which make 
human birth artificial. In order to set humanity free, Neo will have to face many enemies by using technologies and 
self-trust.'})`
* Пример запроса на создание узла, хранящего в себе человека (актера, режиссера)

`CREATE (Keanu:Person {name:'Keanu Reeves'})`
* Пример запроса на создание отношения (ACTED_IN или DIRECTED) между человеком (актером, режиссером) и фильмом

`(Keanu)-[:ACTED_IN]->(TheMatrix)`

**Пример итогового запроса на добавление одного фильма в базу**

    CREATE (TheMatrix:Movie {title:'The Matrix', released:1999, origin:'American', genre:'epic', plot:'A programmer is 
    brought back to reason and reality when learning he was living in a program created by gigantic machines which make 
    human birth artificial. In order to set humanity free, Neo will have to face many enemies by using technologies and 
    self-trust.'})
    CREATE (Keanu:Person {name:'Keanu Reeves'})
    CREATE (Carrie:Person {name:'Carrie-Anne Moss'})
    CREATE (Laurence:Person {name:'Laurence Fishburne'})
    CREATE (Hugo:Person {name:'Hugo Weaving'})
    CREATE (LillyW:Person {name:'Lilly Wachowski'})
    CREATE (LanaW:Person {name:'Lana Wachowski'})
    CREATE (JoelS:Person {name:'Joel Silver'})
    CREATE
      (Keanu)-[:ACTED_IN]->(TheMatrix),
      (Carrie)-[:ACTED_IN]->(TheMatrix),
      (Laurence)-[:ACTED_IN]->(TheMatrix),
      (Hugo)-[:ACTED_IN]->(TheMatrix),
      (LillyW)-[:DIRECTED]->(TheMatrix),
      (LanaW)-[:DIRECTED]->(TheMatrix),
      (JoelS)-[:PRODUCED]->(TheMatrix)
    ;

* Пример запроса на выборку по свойствам

`MATCH (m:Movie {origin: 'American', genre: 'epic'}) RETURN m`

## SQL модель данных
В реляционной модели можно было бы хранить данные следующими двумя способами:  
1) Одна большая таблица с фильмами (точно такая же, как и в [рассмотренном датасете](https://www.kaggle.com/jrobischon/wikipedia-movie-plots)).  

В данном подходе тяжелые запросы будут крайне медленными

2) Пять таблиц. Основные - "Актеры", "Фильмы", "Режиссеры". Дополнительные, возникающие по правилам генерации отношений из-за связей сущностей Фильмы-Актеры и Фильмы-Режиссеры, представляющих собой связи многие-ко-многим - "Играет в", "Снимает".
![sql data](https://pp.userapi.com/c850728/v850728734/d92ad/MS0D7sMNYKQ.jpg)
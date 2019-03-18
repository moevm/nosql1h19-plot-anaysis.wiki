# Описание тестируемого датасета

[Выбранный датасет](https://www.kaggle.com/jrobischon/wikipedia-movie-plots) содержит следующие поля:
* Год выпуска (Release Year)
* Название фильма (Title)
* Происхождение фильма (Origin/Ethnicity)
* Режиссеры (Director)
* Актерский состав (Cast)
* Жанр (Genre)
* Адрес страницы фильма на википедии (Wiki Page)
* Сюжет (Plot)

# NoSQL модель данных (Neo4j)
## Описание модели данных
Необходимо хранить два типа узлов - фильмы (метка Movie) и люди (метка Person), которые участвовали в его создании (актеры и режиссеры). Актеров и режиссеров будем разделять по типам связей (соответственно необходимо еще хранить и два типа связей - метки ACTED_IN и DIRECTED).
![data mockup](https://pp.userapi.com/c851224/v851224324/d443b/cfOTDJ55NqM.jpg)

## Вычисление примерного объема данных
У узлов с меткой *Movie* будет следующий набор свойств:
* _id - Vid = 4b
* title - string => Vt = 2b * Nt, где Nt = 10 в среднем => Vt = 20b
* released - int => Vr = 4b
* origin - string => Vo = 2b * No, где No = 10 в среднем => Vo = 20b
* genre - string => Vg = 2b * Ng, где Ng = 10 в среднем => Vg = 20b
* plot - string => Vp = 2b * Np, где Np = 200 в среднем => Vp = 400b

Суммарный объем памяти, занимаемый одним фильмом (сущностью)
 
**Vmovie** = Vid + Vt + Vr + Vo + Vg + Vp = 468b
#
У узлов с меткой *Person* будет следующий набор свойств:
* _id - Vid = 4b
* name - string => Vn = 2b * Nn, где Nn = 20 в среднем => Vn = 40b

Суммарный объем памяти, занимаемый одним человеком 

**Vperson** = Vid + Vn = 44b
#
Также необходимо хранить _id для каждого типа отношений (ACTED_IN и DIRECTED) 

=> **Vact** = **Vdir** = **Vrel** = 4b
#
В среднем в каждом фильме снимается 5 актеров, каждый фильм создавали 2 режиссера.  
Следовательно суммарный объем для хранения одного фильма будет равен:  
**V** = Vmovie + (Na + Nd) * (Vperson + Vrel), где  
* Na - среднее количество актеров на фильм,  
* Nd - среднее количество режиссеров на фильм.  

**V** = Vmovie + (5 + 2) * (Vperson + Vrel) = 468B + 7 * 48B = 804b
#
Объем данных для хранения **N** фильмов будет равен:  

V(N) = V * N = N * (Vmovie + (Na + Nd) * (Vperson + Vrel))  
V(N) = N * (Vmovie + (5 + 2) * (Vperson + Vrel))= 804 * N  

Датасет содержит почти что 35000 фильмов, следовательно хранение всех фильмов в Neo4j займет около 26Mb (датасет доступен для скачивания в размере 30Mb)

## Запросы
* Пример запроса на создание узла, хранящего в себе фильм

        CREATE (TheMatrix:Movie {title:'The Matrix', released:1999, origin:'American', genre:'epic', plot:'A programmer is 
        brought back to reason and reality when learning he was living in a program created by gigantic machines which 
        make human birth artificial. In order to set humanity free, Neo will have to face many enemies by using 
        technologies and self-trust.'});
* Пример запроса на создание узла, хранящего в себе человека (актера, режиссера)

        CREATE (Keanu:Person {name:'Keanu Reeves'});
* Пример запроса на создание отношения (ACTED_IN или DIRECTED) между человеком (актером, режиссером) и фильмом

        (Keanu)-[:ACTED_IN]->(TheMatrix);
#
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
Таким образом формула количества запросов для одного фильма:  

QueryNum = 1 + 2 * (Na + Nd), где  
* Na - среднее количество актеров на фильм,  
* Nd - среднее количество режиссеров на фильм.  

Количество запросов для **N** фильмов (пусть в среднем в каждом фильме снимается 5 актеров, каждый фильм создавали 2 режиссера):  

QueryNum(N) = N * (1 + 2 * (Na + Nd))  = 15 * N

Пускай в среднем в каждом фильме снимается 5 актеров, каждый фильм создавали 2 режиссера. Количество фильмов ~ 35000, тогда:  

QueryNum(35000) = 35000 * (1 + 2 * (5 + 2)) = 525 000 запросов на добавление в базу 35000 фильмов
#
* Пример запроса на выборку по свойствам

        MATCH (m:Movie {origin: 'American', genre: 'epic'}) 
        RETURN m
        ;

* Пример запроса на выборку по временному периоду  

        MATCH (m:Movie) 
        WHERE m.released >= 1999 AND m.released <= 2005
        RETURN m
        ;

* Пример запроса на поиск изолированных групп

        call algo.unionFind.stream(null,null,{})
        yield nodeId, setId
        return algo.getNodeById(nodeId).title as fragId, setId
        order by setId, fragId
        ;

# SQL модель данных
## Описание модели данных
В реляционной модели можно было бы хранить данные следующим самым оптимальным способом:  
* Пять таблиц. Основные - "Фильмы", "Актеры", "Режиссеры". Дополнительные, возникающие по правилам генерации отношений из-за связей сущностей Фильмы-Актеры и Фильмы-Режиссеры, представляющих собой связи многие-ко-многим - "Играет в", "Снимает".
![sql data](https://pp.userapi.com/c850728/v850728734/d92ad/MS0D7sMNYKQ.jpg)
## Вычисление примерного объема данных
* Таблица "Фильмы"
  - movie_id - INT 4b
  - title - VARCHAR(N), по байту на CHAR N ~ 10
  - released - INT 4b
  - origin - VARCHAR(N), по байту на CHAR N ~ 10
  - genre - VARCHAR(N), по байту на CHAR N ~ 10
  - plot - VARCHAR(N), по байту на CHAR N ~ 200  
**Итог: Vm = 238b на строку в таблице "Фильм"**
* Таблица "Актеры"
  - actor_id - INT 4b
  - name - VARCHAR(N), по байту на CHAR N ~ 20  
**Итог: Va = 24b на строку в таблице "Актеры"**
* Таблица "Режиссеры"
  - director_id - INT 4b
  - name - VARCHAR(N), по байту на CHAR N ~ 20  
**Итог: Vd = 24b на строку в таблице "Режиссеры"**
* Таблица "Играет в"
  - movie_id - INT 4b
  - actor_id - INT 4b  
**Итог: Vam = 8b на строку в таблице "Играет в"**
* Таблица "Снимает"
  - movie_id - INT 4b
  - direcotr_id - INT 4b  
**Итог: Vdm = 8b на строку в таблице "Снимает"**

Возьмем те же средние показатели, что и при оценке объема данных в нереляционной модели (в среднем в каждом фильме снимается 5 актеров, каждый фильм создавали 2 режиссера).  
#
Таким образом при количестве фильмов ~ 35000 получаем:  

V = сумма объемов данных в каждой таблице  
Va = Vd = Vad  
Vam = Vdm = Vmm  
V(N) = N * (Vm + (Na + Nd) * (Vad + Vmm)), где  
* Na - среднее количество актеров на фильм,  
* Nd - среднее количество режиссеров на фильм,
* N - количество фильмов  

V(N) = 462 * N  
V(35000) = 462 * 35000 = 15.4Mb  
## Запросы
* Пример запроса на добавление записи в таблицу "Фильм"

        INSERT INTO Фильмы (title, released, origin, genre, plot) values('The Matrix', 1999, 'American', 'epic', 'A 
        programmer is brought back to reason and reality when learning he was living in a program created by gigantic 
        machines which make human birth artificial. In order to set humanity free, Neo will have to face many enemies by 
        using technologies and self-trust.');
* Пример запросов на добавление записей в таблицы "Актер", "Режиссер"

        INSERT INTO Актеры (name) values('Quentin Tarantino');
        INSERT INTO Режиссеры (name) values('Quentin Tarantino');
* Пример запросов на добавление записей в таблицы "Снимает", "Играет в"

        INSERT INTO Снимает (movie_id, director_id) values('Reservoir dogs', 'Quentin Tarantino');
        INSERT INTO 'Играет в' (movie_id, actor_id) values('Reservoir dogs', 'Quentin Tarantino');
#
**Пример итогового запроса на добавление одного фильма в базу**

        INSERT INTO Фильмы (title, released, origin, genre, plot) values('The Matrix', 1999, 'American', 'epic', 'A 
        programmer is brought back to reason and reality when learning he was living in a program created by gigantic 
        machines which make human birth artificial. In order to set humanity free, Neo will have to face many enemies by 
        using technologies and self-trust.');
        INSERT INTO Актеры (name) values('Keanu Reeves');
        INSERT INTO "Играет в" (movie_id, actor_id) values('The Matrix', LAST_INSERT_ID());
        INSERT INTO Режиссеры (name) values('Lilly Wachowski');
        INSERT INTO "Снимает" (movie_id, actor_id) values('The Matrix', LAST_INSERT_ID());  
Таким образом формула количества запросов для одного фильма точно такая же, как и в NoSQL модели:  

QueryNum = 1 + 2 * (Na + Nd), где  
* Na - среднее количество актеров на фильм,  
* Nd - среднее количество режиссеров на фильм.  

Количество запросов для **N** фильмов (пусть в среднем в каждом фильме снимается 5 актеров, каждый фильм создавали 2 режиссера):  

QueryNum(N) = N * (1 + 2 * (Na + Nd)) = 15 * N

Т.е. 525 000 запросов на создание 35 000 фильмов
#
* Пример запроса на выборку по полям

        SELECT * 
        FROM Фильмы 
        WHERE Фильмы.origin == 'American' AND Фильмы.genre == 'epic'
        AND Фильмы.released >= 1999 AND Фильмы.released <= 2005

# Сравнение SQL и NoSQL
* В SQL реализации модели данных пришлось бы создавать дополнительные таблицы для связей, что увеличивает суммарное количество создаваемых таблиц.
* Данные в SQL модели будут занимать меньший объем (для 35k фильмов 15.4 Mb), по сравнению с данными в NoSQL модели (для 35k фильмов 26 Mb).
* Количество запросов для NoSQL модели данных никак не отличается от SQL
* NoSQL реализация будет выигрывать в структуре и скорости сложных графовых запросах, таких как, например, запрос на получение несвязных подграфов.
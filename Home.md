# Fynances
Программа учета личных финансов.

## Идея и "фишки"

* Основная фишка программы - оффлайн синхронизация. Это будет организовано посредством P2P синхронизации. Каждая версия программы (на компьютере, на телефоне, в вебе) содержит master БД, которая и будет синхронизирована с остальными.
* Программа открытая, без целей продавать или зарабатывать. Вся функциональность доступна.
* Возможна синхронизация и через интернет.

## Используемые технологии

* Язык программирования: Kotlin (https://kotlinlang.org/)
* UI Framework: TornadoFX (https://github.com/edvin/tornadofx)
* Дополнительные визуальные компоненты ControlsFX (http://fxexperience.com/controlsfx/features/)
* База данных: CouchDB (http://couchdb.apache.org/). 
* Встроенная версия для настольного приложения и для телефона: Couchbase lite (http://developer.couchbase.com/documentation/mobile/1.3/installation/java/index.html)
* Для веб версии (если будет) PouchDB (https://pouchdb.com/)
* Для онлайн синхронизации можно использовать условно-бесплатный облачный сервис Cloudant (https://cloudant.com/)
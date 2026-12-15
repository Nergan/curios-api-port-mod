<!-- Копия. Источник: agent-rules/profiles/nergan/tree/minecraft/mods/ports/curios-api-port-mod/AGENTS.md. Правь источник, затем запусти `ws sync`. -->
# Curios API — инструкции для AI-агентов

Порт Curios API на Fabric 1.21.1. Только Fabric. Второй загрузчик не добавлять. `mod_id` — `curios`. Пакет своего кода — `com.curios.mod`. Публичный API остаётся в `top.theillusivec4.curios.api`, чтобы чужой код находил те же имена.

Лицензия исходника — LGPL-3.0-or-later. На MPL-2.0 не перелицензировать. На Modrinth и на Mikchan CDN не публиковать. Jar лежит в GitHub Release `minecraft-1.21.1-fabric`. `.github/workflows/sync-to-gitlab.yml` зеркалит репозиторий и этот релиз в `naragan/curios-api-port-mod`: на GitLab те же название и текст, а файлы — ссылки на скачивание GitHub. Второй jar не заливается. Это не пакет `modpacks-curios`: тот остаётся пропатченным curiosfabric и в сборку не входит. Сборка Kidou берёт GitHub Release через `type: github`. У Kidou 1.1.4 нет типа `gitlab`.

`org.gradle.jvmargs` остаётся `-Xmx2G`. Wrapper не добавлять. Сборка — Gradle 8.11 и JDK 21.

## Поиск готового

Поиск готового: `ws scout help`.

## Локальные инструменты

Kidou — локальный инструмент этой мастерской. Искать сведения о нём в интернете бесполезно: публичной документации нет. Источник — спецификация в `D:\DATA\soft\code\projects\minecraft\modpacks\Kidou-1.1.8-release.jar` и `D:\DATA\soft\code\projects\minecraft\modpacks\AGENTS.md`.

Миксины пишутся на именах Mojang. Сборка ставит `loom.mixin.useLegacyMixinAp = false`: процессор аннотаций Java Kotlin-миксинов не видит, а tiny-remapper переименовывает цели прямо в `remapJar`. После правки миксина проверь, что в классе из `build/libs` цель стала `method_…` или `field_…`. До 1.0.5 миксины целились в промежуточные имена с `remap = false`, и `runClient` падал ещё до меню: в dev-клиенте `InventoryScreenMixin` не находил `method_25426`.

Модель игрока рисует надетые предметы из вложения `curios:inventory`. Серверный reload по-прежнему единственный источник датапака на выделенном сервере. Клиент при старте читает те же файлы из jar модов, а `TrinketsApi` добавляет к этому списку уже надетые предметы из вложения: иначе Sophisticated Backpacks на выделенном клиенте не находит рюкзак и сразу закрывает экран. Окно curios содержит ванильные слоты брони и левой руки. Shift-клик по корзине в креативе очищает и слоты curios.

## Проверка мода и сборки

Работа над модом или сборкой заканчивается только после тестов, проверки запуском локального сервера и локального клиента. Сборка jar без этого не считается готовой.

Из этого каталога: `gradle test`, затем `gradle runClient` до главного меню, затем `gradle runServer` до строки `Done`. Окно и сервер после этого закрыть.

## Craft Anything

См. `agent-rules/profiles/nergan/skills/craft-anything/SKILL.md`.

Порт Curios уже найден: Fabric 1.21.1, публичный API остаётся в `top.theillusivec4.curios.api`, лицензия LGPL-3.0-or-later. Инструмент не ищет вторую реализацию и не переименовывает API. Deep выключен. Чистая комната уместна, только если владелец просит сверить видимое окно слотов; правки пишут в этот исходник. На Modrinth и CDN порт по-прежнему не публикуют.

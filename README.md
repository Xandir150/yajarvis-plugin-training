<p align="center">
  <a href="https://github.com/newfpv/yajarvis-plugin-training/releases/latest"><img src="assets/hero.png" alt="Обучение слова — официальный плагин YaJarvis. Смена фразы активации, разметка срабатываний голосом и вручную, обучение под ваш голос и экспорт примеров." width="100%"></a>
</p>

<p align="center">
  <a href="#установка"><img src="assets/btn-install.png" height="44" alt="Установить из панели"></a>&nbsp;&nbsp;
  <a href="https://github.com/newfpv/yajarvis-plugin-training/releases/latest"><img src="assets/btn-release.png" height="44" alt="Последний релиз"></a>&nbsp;&nbsp;
  <a href="https://docs.neewfpv.com/yajarvis/"><img src="assets/btn-wiki.png" height="44" alt="Открыть Вики"></a>
</p>

<p align="center">
  <a href="https://github.com/newfpv/yajarvis-plugin-training/releases/latest"><img src="https://img.shields.io/github/v/release/newfpv/yajarvis-plugin-training?style=flat-square&amp;label=release&amp;color=23232e&amp;labelColor=14141b" alt="Последний релиз"></a>
  <a href="https://github.com/newfpv/yajarvis-plugin-training/actions/workflows/release.yml"><img src="https://img.shields.io/github/actions/workflow/status/newfpv/yajarvis-plugin-training/release.yml?style=flat-square&amp;label=build&amp;color=23232e&amp;labelColor=14141b" alt="Сборка"></a>
  <a href="https://github.com/newfpv/yajarvis-plugin-training/stargazers"><img src="https://img.shields.io/github/stars/newfpv/yajarvis-plugin-training?style=flat-square&amp;color=23232e&amp;labelColor=14141b" alt="Звёзды"></a>
  <img src="https://img.shields.io/badge/Rust-23232e?style=flat-square&amp;labelColor=14141b" alt="Rust">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-23232e?style=flat-square&amp;labelColor=14141b" alt="Лицензия MIT"></a>
</p>

<br>

<p align="center">
  <img src="assets/features.png" alt="Возможности плагина «Обучение слова»" width="100%">
</p>

## Возможности

- Смена слова активации.
- Разметка срабатываний голосом и вручную в панели.
- Обучение под ваш голос на тех же признаках, что использует колонка.
- Экспорт примеров в Яндекс Диск (только папка приложения).

## Установка

1. Откройте панель колонки с [YaJarvis](https://github.com/newfpv/YaJarvis) 0.10.0 или новее.
2. «Плагины» → «Каталог» → «Обучение слова» → «Установить».

Колонка сама скачает архив из [последнего релиза](https://github.com/newfpv/yajarvis-plugin-training/releases/latest), сверит контрольную сумму
и будет обновлять плагин, когда выйдет новая версия. Подходят колонки на arm64 и armv7.

## Настройки

Настройки плагина — на его странице в панели колонки: «Плагины» → «Обучение слова». Там же вход в аккаунт, если он нужен.

## Для разработчиков

```sh
cargo test --locked --workspace   # тесты
sh build.sh                       # dist/jarvis-plugin-arm64.zip и armv7 (нужны Rust, zig и cargo-zigbuild)
```

Выпуск версии: поднимите `version` в `plugin.json`, поставьте тег `v<версия>` и отправьте его —
GitHub Actions соберёт архив, `SHA256SUMS` и опубликует релиз. Каталог плагинов берёт версию из
[`plugins/index.json`](https://github.com/newfpv/YaJarvis/blob/main/plugins/index.json) ядра — обновите её там же.

<p align="center"><sub>Официальный плагин <a href="https://github.com/newfpv/YaJarvis">YaJarvis</a> · MIT</sub></p>
